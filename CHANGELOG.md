# Changelog

## 0.2.3 — 2026-11-30

### Changed

- `tfluna.block_read` reads its five words with `bytes.read_u16_le`, and `tfframe.sample_of` reads the three words of a data frame with it, in place of the private `le16` and `word`, which are removed. No signature and no answer changed. The package needs novo 0.26.7 or later, whose reader over a `DevBytes` links no larger than the shifts: the image of `examples/range_reader.nv`, flash total, is 14,716 bytes on nrf52840-dk, 16,196 on nrf54lm20-dk and 9,108 on nrf52-qemu, equal before and after.

## 0.2.2 — 2026-11-29

The package asks for devices-nv ^0.4.1, the release the migrated drivers ask for, and for novo 0.26.3 or later, for the sign extension that the standard library holds.

### Changed

- `temp_of_reg` is `bits.sign_extend(raw, 16) * 10`.  No signature and no answer changed.
- `le16` keeps its body: `bytes.read_u16_le` over a `DevBytes` makes the image of `examples/range_reader.nv` 124 bytes larger on nrf52840-dk and on nrf54lm20-dk and 12 larger on nrf52-qemu.  The package has no register port, so `RegPort` does not apply, and `i2c_setup` keeps its body because it takes no pin port.
- Image size of `examples/range_reader.nv`, flash total, before and after: 14,716 bytes on nrf52840-dk, 16,196 on nrf54lm20-dk and 9,108 on nrf52-qemu, equal in each.

## 0.2.1 — 2026-11-27

The README example and `examples/range_reader.nv` call `sensor.trigger_mode` without a binding.  No signature of the package changed.

## 0.2.0 — 2026-11-12

The release depends on devices-nv 0.4.0 and embedded-hal-nv 0.4.0.

- The TFmini-S's ambient saturation (distance 65532) is now `RangeBlinded` and its signal
  saturation (65534) `RangeSaturated`; they were `RangeFault` and `RangeOutOfRange`.
  *Migration:* a `match` on `RangeStatus` with no wildcard adds the two arms, as devices-nv
  0.4.0 requires; a program that tested for `RangeFault` to catch the ambient case tests
  for `RangeBlinded`.
- `TfUart.device_id` answers `None`: the parts have no identification register on the UART,
  and the packed firmware version no longer stands in `who`.  `device_firmware` answers the
  version as a `FwVersion`; `uart_id` is replaced by `uart_firmware`, and `fw_of` unpacks
  `major << 16 | minor << 8 | revision`.  `device_probe` on the UART form is therefore
  `false`.
- `TfLunaI2c.device_firmware` answers the version registers as a `FwVersion`
  (`firmware_read`); `device_id` is unchanged.

## 0.1.0

The first release: a driver for Benewake's TF-Luna and TFmini-S lidar rangefinders.

- `tfframe`: the 9-byte data frame, the command frames (`5A`, length, ID, payload,
  checksum), a frame reader that takes one byte at a time, the rates each chip takes
  (500 / n Hz for the TF-Luna, 1000 / n Hz for the TFmini-S), and the reading a data
  frame means, with the distance in millimetres and a `RangeStatus`. The reader drops
  one byte at a time after a bad checksum, so a header inside the dropped bytes
  starts the next frame.
- `tfluna`: `TfUart` for either chip on a UART, implementing `Rangefinder` and
  `Identifiable`; the commands for the output frequency, the output format, the output
  switch, the trigger, the baud rate, save, restore and reset, and the firmware version;
  `TfLunaI2c` for the TF-Luna at address 0x10, with the register block read in one
  transaction, the mode, trigger, enable, rate, power-mode, save, restore, reboot and
  address registers, and the signature "LUNA" and the version as the ID.
- The reading path takes the newest frame on the line and not the first, waits at most
  100 ms for a command, one second for a save and 1.2 s for a frame, and sends a right
  checksum in every command.
- The device program `examples/range_reader.nv`, a TF-Luna reader over I2C. Built for
  the nRF52840 DK it is 14,184 B of flash and for the nRF54LM20 DK 15,648 B.
- Line coverage of `src/` is 100 %, measured with `tests/coverage.sh`.

### Known

- Hardware verification: NOT VERIFIED. No board on the bench carries either sensor.
- The time a triggered I2C measurement takes is not stated by the TF-Luna manual;
  `range_start` answers 12 ms, the longest time the manual states for one ranging in the
  ultra-low power wake-up (section 6.11.2).
- The manual gives no bit meaning for the TF-Luna's I2C error register; the driver
  answers the word.
- Whether the answer to a baud-rate command arrives at the old or the new rate is not
  stated by either manual; `baud_set` waits for it at the old rate and answers whether it came.
- Not implemented: the amplitude threshold, the dummy distance, the distance limits, the
  on/off mode, the filters, the dual-frequency switch, the timestamp and device-ID output
  formats, the PIX text format, the serial number and full version string, the ultra-low
  power mode over the UART, and the TFmini-S's command-frame I2C protocol.
- `BoardUart` is the board's console. On the Nordic DKs it is the log transport, so a
  program that reads a UART lidar and prints needs a second serial port, which the board
  packages do not offer. The device program uses the I2C form.
- The `[tier]` of the manifest is `embedded`, the strictest, so the modules also check
  at `rt` and `system`.
