For the zeroth lab, the following starts up an emulator and connects the serial interface to the terminal:
```sh
qemu-system-arm -M microbit -device loader,file=echo.hex -serial stdio
```