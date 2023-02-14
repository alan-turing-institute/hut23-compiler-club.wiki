## Flashing hex files onto the micro:bit

Connect the micro:bit to usb, then the following should work:
```sh
cp myfile.hex /Volumes/MICROBIT
```

## Talking to the micro:bit over serial

The serial interface will be something like
```
/dev/cu.usbmodem9999
```
where the `9999` will be different. (If there are two of these devices, you are on your own!)

You can then connect with GNU screen:
```
screen /dev/cu.usbmodem9999 9600
```
Note that to **quit** `screen` you need to do C-a C-\ ("control-a, control-backslash") otherwise `screen` won't quit properly and you'll block the line. 

[These instructions](https://support.microbit.org/support/solutions/articles/19000022103-outputing-serial-data-from-the-micro-bit-to-a-computer) say that you should use a baud rate of 115200 rather than 9600, but both ends need to agree. The `echo.c` program from Lab 0 of the Oxford course requires 9600. 