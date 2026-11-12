# tfluna-nv

A driver for two lidar rangefinders from Benewake (Beijing) Co. Ltd.: the
TF-Luna, which measures from 0.2 m to 8 m, and the TFmini-S, which measures
from 0.1 m to 12 m. Both send a 9-byte data frame over a UART at 115200 baud,
8 data bits, no parity, 1 stop bit, and take command frames on the same
line; the TF-Luna also has an I2C interface at address 0x10. The package
implements `Rangefinder` and `Identifiable` of
[devices-nv](https://novo-lang.org/packages/devices-nv) and reads the distance
in millimetres with a status.

**Hardware verification: NOT VERIFIED.** No board on the bench carries these
sensors, so the driver has run only against doubles of the line and of the
register file, in the host suite. The device program below builds for the
nRF52840 DK and the nRF54LM20 DK and has not been flashed.

## Install

```sh
novo pkg add tfluna-nv
```

The device program is `examples/range_reader.nv`.  Make it the `main` of a
package that depends on this one and build it for a board:

```sh
novo build --target=nrf52840-dk src/main.nv
novo build --target=nrf54lm20-dk src/main.nv
```

## The device program

`examples/range_reader.nv` reads a TF-Luna over I2C in trigger mode and prints
a line about ten times a second over the board's console:

```
range 1234 mm
weak 4010 mm
out of range
```

```novo norun:needs-pkg
use embedded_hal.{ BoardI2c, BoardTimer }
use dev_range.{ RangeReading, Rangefinder }
use dev_bus
use tfluna.{ TfLunaI2c }

// Writes `n`, 0 or more, in decimal.  Formatting into a string would
// allocate, which @tier(embedded) refuses, so each digit goes out as a
// byte.  An Int has at most 19 decimal digits, which bounds both loops.
@tier(embedded)
fn digits(n: Int) [hw]
    var div = 1
    for _k in 0..18
        if div <= n / 10
            div = div * 10
    for _k in 0..19
        if div > 0
            hal.uart.write_byte(48 + n / div % 10)
            div = div / 10

// Writes the line for a reading.
@tier(embedded)
fn report(r: RangeReading) [hw]
    match r.status
        RangeValid      =>
            hal.uart.write("range ")
            digits(r.mm)
            hal.uart.write(" mm\n")
        RangeWeak       =>
            hal.uart.write("weak ")
            digits(r.mm)
            hal.uart.write(" mm\n")
        RangeOutOfRange => hal.uart.write("out of range\n")
        RangeNoTarget   => hal.uart.write("no target\n")
        RangeFault      => hal.uart.write("sensor fault\n")
        RangeBlinded    => hal.uart.write("blinded by ambient light\n")
        RangeSaturated  => hal.uart.write("signal saturated\n")

@tier(embedded)
fn main() [hw]
    bsp.board.init()
    let sensor = TfLunaI2c.attach(BoardI2c { id: 0 }, BoardTimer { id: 0 }, dev_bus.wiring_i2c(0, 0x10))
    if not sensor.begin()
        hal.uart.write("no answer from the sensor at 0x10\n")
    let _ = sensor.trigger_mode(true)
    while true
        let wait_us = sensor.range_start()
        if wait_us < 0
            hal.uart.write("no answer\n")
        else
            hal.timer.delay_us(wait_us)
            match sensor.range_read()
                Some(r) => report(r)
                None    => hal.uart.write("no answer\n")
        hal.timer.delay_ms(100)
```

The program is `examples/range_reader.nv`. A board package that
depends on this package builds it as its `main`. `tests/device_build.sh` does so
from a scratch package for the two boards below and for the emulated board,
where it runs the image and checks that the program reports that the sensor
does not answer:

```sh
bash tests/device_build.sh
probe-rs run --chip nRF52840_xxAA main.elf
```

| Image | Flash | Of which program |
|---|---|---|
| `nrf52840-dk` | 14,316 B | 3,608 B |
| `nrf54lm20-dk` | 15,780 B | 4,042 B |

The numbers are from the build's memory report. Flash also holds the runtime and
the compiler's support library. The arena, the runtime's heap, is reserved
whether or not the program uses it; the driver allocates nothing in it.

Wiring: pin 5 of the TF-Luna to ground selects I2C; pin 2 is SDA and pin 3 is
SCL; the supply on pin 1 is 3.7 V to 5.2 V, and the part has no polarity or
overvoltage protection. The signal level is 3.3 V. The Nordic DKs drive I2C with
a TWIM, on the pins `docs/hal/README.md` names under "The Nordic DKs' buses".
A reply from the sensor over a DK's bus is NOT VERIFIED until the driver rig
carries one.

## What the package contains

| Module | Holds |
|---|---|
| `tfframe` | The frame reader, the command frames, the checksum, the rates each chip takes, the distance in millimetres and the status of a data frame. It uses no bus and no clock. |
| `tfluna` | `TfUart` for a TF-Luna or a TFmini-S on a UART, `TfLunaI2c` for a TF-Luna on I2C, the `TfPort` trait the protocol functions run over, and the register functions of the I2C form. |

## What the sensors send

A data frame is nine bytes: `59 59`, the distance, the signal strength, the chip
temperature, and a checksum, which is the low eight bits of the sum of the
first eight bytes (TF-Luna manual SJ-PM-TF-Luna A05, Appendix I; TFmini-S
manual SJ-PM-TFmini-S A01, section 5.3). The distance is in centimetres unless
the sensor is set to the millimetre format. The temperature is the word divided
by 8, less 256, in degrees Celsius.

A command frame is `5A`, the length of the whole frame, the command ID, the
payload (little endian) and a checksum of the same kind. The sensor answers with
a frame of the same form (A05 Appendix II; A01 section 7.3).

`reading_of` turns a data frame into a distance and a status:

| Condition | Status | Distance |
|---|---|---|
| TF-Luna: strength under 100 and distance 0 | `RangeNoTarget` | 0 |
| TFmini-S: distance 65535 | `RangeNoTarget` | 0 |
| TFmini-S: distance 65534, the signal saturated | `RangeSaturated` | 0 |
| TFmini-S: distance 65532, the ambient light saturated the receiver | `RangeBlinded` | 0 |
| Distance under 20 cm or over 8 m (TF-Luna); under 10 cm or over 12 m (TFmini-S) | `RangeOutOfRange` | 0 |
| Strength under 100 with a distance; TF-Luna strength from 32768 | `RangeWeak` | the distance |
| Otherwise | `RangeValid` | the distance |

## The rules a user needs

1. The sensor's output frequency is 500 / n Hz for the TF-Luna and 1000 / n Hz for
   the TFmini-S, where n is an integer; 0 is trigger mode. `rate_set` refuses a
   frequency the chip does not take, without sending anything.
2. A setting changes at once and is lost at power-off unless it is saved. `save`
   sends the save command and waits the second the TFmini-S manual asks for.
   `restore` sends the restore and then a save, because on the TFmini-S the
   restore holds only after a save (TFmini-S User Manual, Attachment 2).
3. The TF-Luna does not compare the checksum of a command by default. The driver
   always sends the right one, so a command works whether or not the comparison
   is switched on.
4. In continuous mode the line holds old frames. `TfUart.range_read` reads
   everything that is waiting and answers the newest data frame.
5. Every wait ends: a command waits 100 ms for its answer, a save one second, a
   data frame 1.2 s.
6. The I2C form reads the register block 0x00 to 0x09 in one transaction, so the
   distance, strength, temperature, tick and error word belong to one result.
   After a write the sensor needs 100 ms (A05 section 6.3); the setters wait it.
7. The TF-Luna's I2C temperature register is in hundredths of a degree (A05
   Appendix III), where the UART frame is the word divided by 8, less 256.
8. In I2C mode the distance register is in centimetres.
9. `TfUart` holds whether the sensor is in the millimetre format and in trigger mode.
   After `format_mm` or `rate(0)` the program builds the value again with
   `with_mm` or `with_trigger`.
10. Neither part has an identification register on the UART, so `TfUart.device_id` answers
    `None` and `device_probe` is `false`; `device_firmware` answers the version as a
    `FwVersion` (`major`, `minor`, `patch`). The I2C form answers the signature "LUNA"
    (`SIGNATURE`) in `who` and the version in `rev`, and `device_firmware` answers the same
    version.

## What is not included

- The TFmini-S in I2C mode. The command `5A 05 0A 01 SU` (`i2c_mode_send`)
  switches it; the sensor then speaks its command frames over I2C, which this
  package does not drive. The TFmini-S has no I2C interface until the command
  is sent.
- The amplitude threshold, the dummy distance and the distance limits, the
  on/off mode on pin 6, the filters, the dual-frequency switch, the timestamp and
  device-ID output formats, the PIX text format, the serial number and the full
  version string.
- The ultra-low power mode over the UART. Over I2C it is written (`ultra_low_power`)
  and not tested on a part.

## Where the traits fall short

- `BoardUart` is the board's console and there is no second serial handle: on the Nordic
  DKs it is the log transport, RTT, or UARTE0 with `--hci-uart=physical`, which is also the
  stream a program prints on, so a UART peripheral cannot be read while the program prints.
  The device program therefore uses the I2C form.

## Related packages

- [vl53l1x-nv](https://novo-lang.org/packages/vl53l1x-nv) and
  [hcsr04-nv](https://novo-lang.org/packages/hcsr04-nv) implement the same
  `Rangefinder` for a time-of-flight sensor and an ultrasonic module.
- [devices-nv](https://novo-lang.org/packages/devices-nv) defines `Rangefinder`
  and `Identifiable`; [embedded-hal-nv](https://novo-lang.org/packages/embedded-hal-nv)
  defines `UartRx`, `UartTx`, `I2cBus` and `Timer`.

## Tests

`novo test --isolate tests/tfluna_tests.nv` runs the suite on the host.
It checks the command frames against the examples in the two
manuals (the version request `5A 04 01 5F`, the trigger `5A 04 04 62`, the format
frames `5A 05 05 01 65` and `5A 05 05 06 6A`, the 1000 Hz frame `5A 06 03 E8 03 4E`),
a data frame and its checksum, the reader's recovery after a bad checksum, the status of
each abnormal value, and every command and register write against doubles of the line
and of the register file. `bash tests/coverage.sh` measures the line coverage of `src/`.

## Sources

- TF-Luna Product Manual, SJ-PM-TF-Luna A05 (Benewake; revision A05 dated 2020-07-23).
- Product Manual of TFmini-S, SJ-PM-TFmini-S A01 (Benewake), and the TFmini-S User
  Manual, REV 01/04/2024.
- Read for fixes, not ported: the Rust crates `tf-luna` 0.1.0 and `tf-luna-rs` 0.1.0.

## Licence

Apache-2.0.
