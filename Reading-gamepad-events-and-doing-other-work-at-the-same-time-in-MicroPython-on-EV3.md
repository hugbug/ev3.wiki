In [[Using Xbox One Controller with MicroPython on EV3]] we had the main program loop where we read events from the gamepad virtual device file:

```python
# open file in binary mode
in_file = open("/dev/input/event2", "rb")
# Read from the file
event = in_file.read(EVENT_SIZE)

while event:
    (tv_sec, tv_usec, ev_type, code, value) = struct.unpack(FORMAT, event)
    if ev_type == 3 and code == 0:
        left_stick_x = value
    ...
    # Read another event
    event = in_file.read(EVENT_SIZE)
```

This works well as long as our program needs to process only gamepad events. But what if we want to read other sensors and react on their changes accordingly? The function `in_file.read` blocks the program execution until a new event from gamepad is generated. It can be a long time between events, many seconds if the thumb stick isn't actively used.

With full featured Python this is solved using multithreading - one thread reads events from the gamepad and another thread does other work such as checking sensors or changing motors power. As an example see article [How to connect a PS3 Sixaxis gamepad to an EV3 brick via Bluetooth](https://antonsmindstorms.com/2019/04/24/how-to-connec-a-ps3-sixaxis-gamepad-to-an-ev3-brick/) by Anton Vanhoucke.

But there is no multithreading in MicroPython. So what can we do about this? Luckily there is a solution and it happens to be a simple one if you know about it. MicroPython does support [event polling mechanism](https://docs.micropython.org/en/latest/library/uselect.html). It is meant to write a code which can wait for a new data on a stream. Waiting isn't really what we want, right? However the wait-function has a parameter telling how long to wait until abort the waiting. By using value `0` as parameter we essentially transform the **waiting for event** to **checking if there are events to proceed**.

The return value of the wait-function tells us if there any events. That allows us to rewrite the main program loop to something like this (pseudo-code):

```python
in_file = open("/dev/input/event2", "rb")
while True:
    signal = wait_for_event(in_file, 0)
    if signal != None:
        event = in_file.read(EVENT_SIZE)
        (tv_sec, tv_usec, ev_type, code, value) = struct.unpack(FORMAT, event)
        if ev_type == 3 and code == 0:
            left_stick_x = value
        ...
    else:
        do_other_work()
```

Now the function `in_file.read` never blocks because we call it when we know that there is data in `in_file`.

The actual MicroPython code:

```python
gamepad_infile = open("/dev/input/event2", "rb")

event_selector = uselect.poll()
event_selector.register(gamepad_infile, uselect.POLLIN)

while True:
    events = event_selector.poll(0)
    if (len(events) > 0 and events[0][1] & uselect.POLLIN):
        process_gamepad_event(gamepad_infile)
    else:
        # This code is executed when there are no gamepad events to proceed.
        # Here we can check sensors or do some other work.
        automatic_gearbox_control()
        time.sleep(0.010) # sleep a little to reduce CPU load and power consumption
```

For a complete example please see [my program](https://github.com/hugbug/ev3/tree/master/rov3r%2B) for **Rov3r+** [MOC-20177](https://rebrickable.com/mocs/MOC-20177).