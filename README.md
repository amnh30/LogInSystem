# LCD Keypad Login System

A four-digit password entry on a 16x2 LCD and 4x4 keypad: digits are echoed as
`*`, `=` submits, a correct password prints "Welcome Ahmed" and raises PB5, and
three wrong attempts end the session.

## Hardware

| Signal | Pin |
| --- | --- |
| 16x2 LCD | `HLCD` driver pins (see `HLCD_config.h`) |
| 4x4 keypad | `HKPD` driver pins (see `HKPD_config.h`) |
| Success output | PB5 |

The password is the `PASSWORD` constant in `Main.c` (1234). It is stored in
plain text in the source, which is fine for a lab exercise and not for anything
real.

## Structure

- `Main.c` — the attempt loop: read keypad, build the number, compare, count
  trials.
- `HKPD_*` — keypad driver.
- `HLCD/` — LCD driver.
- `MDIO/` — DIO driver used by both HAL drivers.
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `WhatsApp Video ...mp4` — demo video.

## Build and run

Target is an AVR ATmega32 at 8 MHz.

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c HLCD/HLCD_program.c HKPD_program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
