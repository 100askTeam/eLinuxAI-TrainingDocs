---
sidebar_position: 13
---
# 1.3 utime API

The module implements a subset of the corresponding CPython module, as described below. For more information, see the original CPython documentation: [time](https://docs.python.org/3.5/library/time.html#module-time).

`utime` The module provides the functionality to obtain the current time and date, measure time intervals and delays.

**Age of Time**: Unix ports use the POSIX system era as standard, which is 1970-01-01 00:00:00 UTC.

**Maintain actual calendar date/time**: This requires a real-time clock (RTC). On systems with underlying OSes (including some RTOSes), RTC may be implied.OS/RTOSThe function is responsible for the date/time query, and is done outside of MicroPython, using only OS APIs to query the date/time.

## Function {#函数}

### `localtime`

```
utime.localtime([secs])
```



Converts the time from the epoch (see above) in seconds to an 8-bit set containing: (year, month, day, hour, minute, second, working day, late period) If no seconds are provided or none, the current time is used from RTC.

- Years include the century (e.g. 2014).
- Month is 1-12
- mday is 1-31
- Hours are 0-23
- Minutes are 0-59
- Seconds are 0-59 Monday to Sunday working days are 0-6
- 1-366 of 366 results

### `mktime`

```
utime.mktime()
```



This is an inverse function of local time. Its parameters are a complete octal set representing the time expressed in local time. It returns an integer, which is the number of seconds since 1970-01-01 00:00:00.

### `sleep`

```
utime.sleep(seconds)
```



Sleep the given number of seconds. Some circuit boards may accept seconds as a floating point number to sleep for a few seconds. Note that other boards may not accept floating point parameters because of compatibility with their use `sleep_ms()` and `sleep_us()` Function.

### `sleep_ms`

```
utime.sleep_ms(ms)
```



The delay in milliseconds given should be positive or 0.

### `sleep_us`

```
utime.sleep_us(us)
```



The delay for the given microseconds should be positive or 0.

### `ticks_ms`

```
utime.ticks_ms()
```



Returns an incremental millisecond counter with an arbitrary reference point, which rolls back after a certain value.

The envelope value is not explicitly publicized, but we call it TICKS_MAX to simplify discussion. The period of the value is TICKS_PERIOD = TICKS_MAX + 1. TICKS_PERIOD is guaranteed to be the power of 2, but may vary between hardware ports. The same endpoint value is used for all `ticks_ms()`，`ticks_us()`，`ticks_cpu()` The functions (for simplicity). Therefore, these functions will return values in the range &#91;0 .. TICKS_MAX&#93;, including the total TICKS_PERIOD value. Note that only non-negative values are used. In most cases, you should consider the values returned by these functions as opaque. The only operation available is to `ticks_diff()` and `ticks_add()` Function, as described below.

> Note: standard mathematical operations are performed directly on these values `（+， - ）` Or Relational Operator `（<，<=，>，> =）` Performing a mathematical operation and passing its result as an argument to ticks_diff() or ticks_add() will also result in invalid results for the latter functions.

### `ticks_us`

```
utime.ticks_us()
```



Like the one above. `ticks_ms()` The same, but in microseconds.

### `ticks_cpu`

```
utime.ticks_cpu()
```



Similar to `ticks_ms()` and `ticks_us()` This is usually the CPU clock, which is why the function is named in this way. But it does not have to be the CPU clock, but can use some other timing source available in the system (e.g., a high-resolution timer). `utime` The module level does not specify the exact time unit (resolution) for this function, but the documentation for specific hardware may provide more specific information. This feature is used for very fine benchmarking or very compact real-time loops. Avoid using it in portable code.

### `ticks_add`

```
utime.ticks_add(ticks, delta)
```



The offset value is calculated by a given number, either positive or negative. Given a ticks value, the function allows to calculate the ticks value delta ticks after or before the tick value's modulo arithmetic definition (see above). `ticks_ms()` The ticks parameter must be called. `ticks_ms()`，`ticks_us()` or `ticks_cpu()` Function (or call from previous)`ticks_add()` However, delta can be an arbitrary integer or numeric expression. ticks_add() is useful for calculating the due date of events/tasks. (Note: you must use the ticks_add() function to calculate the due date of events/tasks.)`ticks_diff()` The function to handle the deadline.)

Example:

```
## Find out what ticks value there was 100ms ago
print(ticks_add(time.ticks_ms(), -100))

## Calculate deadline for operation and test for it
deadline = ticks_add(time.ticks_ms(), 200)
while ticks_diff(deadline, time.ticks_ms()) > 0:
    do_a_little_of_something()

## Find out TICKS_MAX used by this port
print(ticks_add(0, -1))
```



### `ticks_diff`

```
utime.ticks_diff(ticks1, ticks2)
```



Measured from `ticks_ms()`，`ticks_us()` or `ticks_cpu()` The difference between the values returned by the function as a symbolic value that can be wrapped around.

The parameters are in the same order as the subtraction operator, `ticks_diff(ticks1, ticks2)` and `ticks1 - ticks2` have the same meaning. However, `ticks_ms()` The values returned by the function may be looped back, so using the subtraction method directly will produce incorrect results. `ticks_diff()`. The function returns &#91;-TICKS_PERIOD / 2 .TICKS_PERIOD / 2-1&#93; **Symbols** Value (this is a typical range definition for binary integers with binary symbols). If the result is negative, it means that ticks1 is earlier than ticks2. Otherwise, it means that ticks1 occurs after ticks2. If ticks1 and ticks2 are not more than TICKS_PERIOD/2-1 apart, only &#42;&#42; is retained. If not, the incorrect result will be returned. Specifically, if two scale values are separated by TICKS_PERIOD / 2-1 scale, the value is returned by the function. However, if a real-time TICKS_PERIOD/2 has been passed between them, the function returns -TICKS_PERIOD/2, i.e. the resulting value will be wrapped around to a negative range of possible values.

This is an unofficial reason for the restriction: assuming you are locked in a room, The passage of time could not be monitored except for the standard 12-hour period. And then, If you look at the dashboard now, I don't watch for 13 hours anymore (e.g. If you sleep for a long time) So once you look again, You probably think it's only been an hour. In order to avoid this error, please check the clock regularly. Your application should do the same. The metaphor of "too long sleep" also directly maps application behavior: do not let your application run any single task too long. Step-by-step missions are performed and time is counted between them.

`ticks_diff()` Designed to adapt to various use patterns, including:

- Timeout query. In this case, the sequence of events is known, and you only deal with `ticks_diff()` Positive results:

```
## Wait for GPIO pin to be asserted, but at most 500us
start = time.ticks_us()
while pin.value() == 0:
    if time.ticks_diff(time.ticks_us(), start) > 500:
        raise TimeoutError
```



- In this case, if the event expires, the ticks_diff() result may be negative:

```
## This code snippet is not optimized
now = time.ticks_ms()
scheduled_time = task.scheduled_time()
if ticks_diff(scheduled_time, now) > 0:
    print("Too early, let's nap")
    sleep_ms(ticks_diff(scheduled_time, now))
    task.run()
elif ticks_diff(scheduled_time, now) == 0:
    print("Right at time!")
    task.run()
elif ticks_diff(scheduled_time, now) < 0:
    print("Oops, running late, tell task to run faster!")
    task.run(run_faster=true)
```



> Warning: Do not place `time()` Value passed to `ticks_diff()` You should use the usual mathematical operations on them. But note, `time()` It may (and will) spill over.

### `time`

```
utime.time()
```



Returns the number of seconds since the epoch, assuming that the base RTC is set and maintained as described above. If RTC is not set, this function returns the number of seconds since the specified hardware port reference time (for embedded circuit boards with battery-free RTCs, usually after powering or resetting). If you are developing portable MicroPython applications, you should not rely on this function to provide a precision greater than second. If you need higher precision, use `ticks_ms()` and `ticks_us()` Function, if you need calendar time, `localtime()` No parameters is a better option.

#### Differences with CPython {#与cpython的区别}

In CPython, this function returns the number of seconds since the Unix era (1970-01-01 00:00 UTC) as a floating point number, usually with microsecond accuracy. Using MicroPython, only the Unix port uses the same era, and returns subsecond accuracy if floating-point accuracy is allowed. Embedded hardware usually does not have floating-point accuracy to represent long time ranges and subsecond accuracy, so they use integer values with second precision. Some embedded hardware also lacks a battery-powered RTC, so it returns the number of seconds since the last power-up or other relative hardware specific point (such as reset).

### `ticks`

```
time.ticks()
```



Equal to `time.ticks_ms`

### `clock`

```
time.clock()
```



Acquisition `clock` Object

#### Return value {#返回值}

`clock` Object

## Class `clock` {#类-clock}

### Constructive function {#构造函数}

```
time.clock()
```



### `clock` Function {#clock函数}

#### `tick`

```
clock.tick()
```



Recording start time (ms), and `clock.fps()` Combined use can be calculated `fps`

#### `fps`

```
clock.fps()
```



Based on the last call `clock.tick()` The frame rate is calculated by now (`fps`）

For example:

```
import time
clock = time.clock()
while True:
    clock.tick()
    time.sleep(0.1)
    print("fps = ",clock.fps())
```



#### `reset`

```
clock.reset()
```



Reset all tags

#### `avg`

```
clock.avg()
```



Based on the last call `clock.tick()` Calculate the time spent per frame by now
