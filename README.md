# Arduino and FPGA Interface Experiments

Hardware-interface experiments connecting Arduino-compatible boards, camera modules, and an FPGA. The examples explore SPI transfers, I2C reception, image capture, and buffering, with Arduino sketches alongside FPGA SPI logic and a Vivado project.

## Repository map

| Path | Purpose |
| --- | --- |
| [`CT1_NANO_MASTER/`](CT1_NANO_MASTER/) | SPI master test sending a 256-byte pattern |
| [`CT1_NANO_SLAVE/`](CT1_NANO_SLAVE/) | SPI slave reception using AVR-specific registers and an interrupt handler |
| [`NANO_CT1_FPGA/`](NANO_CT1_FPGA/) | I2C reception and SPI transfer experiment with an 86,400-byte buffer |
| [`CT1_FPGA/`](CT1_FPGA/) | Additional FPGA-interface sketch |
| [`2CAM/`](2CAM/) | Dual-camera capture experiment based on an ArduCAM example |
| [`ArduCAM_Mini_5MP_OV5642_Plus_Functions/`](ArduCAM_Mini_5MP_OV5642_Plus_Functions/) | Camera-module example and configuration |
| [`Interface_FPGA_Arduino/`](Interface_FPGA_Arduino/) | Vivado project and FPGA SPI modules |
| [`neat-matrix-library-main/`](neat-matrix-library-main/) | Bundled third-party C matrix library with its own documentation and license |

## Tools and hardware

- Arduino IDE with the core for the board used by the selected sketch
- The `SPI` and `Wire` libraries where included
- ArduCAM and SD libraries for camera examples
- Vivado for [`project_6.xpr`](Interface_FPGA_Arduino/project_6.xpr)
- A compatible FPGA board and the camera model selected in the sketch and `memorysaver.h`

Different sketches target different configurations. `CT1_NANO_SLAVE.ino` uses AVR registers, while the large buffer in `NANO_CT1_FPGA.ino` needs substantially more RAM than a classic ATmega328P Nano provides. Choose the board according to the actual sketch requirements.

## Starting with the SPI master experiment

1. Open [`CT1_NANO_MASTER.ino`](CT1_NANO_MASTER/CT1_NANO_MASTER.ino).
2. Check the SPI wiring and chip-select connection. This sketch sets `ssFPGA` to pin 9.
3. Match the receiver to the configured MSB-first, SPI mode 3 transaction at a requested 2 MHz clock.
4. Upload to a compatible board and open a serial terminal at 2,000,000 baud.
5. Send `R` to trigger transmission of a `0xff` marker followed by byte values 0 through 255.

The FPGA logic is available in [`SPI_slave.v`](Interface_FPGA_Arduino/project_6.srcs/sources_1/new/SPI_slave.v) and [`spi_byte_if.v`](Interface_FPGA_Arduino/project_6.srcs/sources_1/new/spi_byte_if.v). Check their edge timing against the selected sketch. Use the supplied [`SPI testbench`](Interface_FPGA_Arduino/project_6.srcs/sim_1/new/spi_tb.sv) as a starting point.

## Integration notes

The sketches preserve experimental pin assignments, buffer sizes, and clock settings. Verify the selected board's RAM, supported bus speed, and FPGA I/O voltage before hardware integration. Camera selection macros should match the installed module. Some original example comments mention camera models different from the active macro.

## Attribution

The camera examples retain ArduCAM author headers. The bundled [Neat Matrix Library](https://github.com/nomemory/neat-matrix-library) retains its own [README](neat-matrix-library-main/README.md) and [Apache 2.0 license](neat-matrix-library-main/LICENSE). These materials are included as dependencies and references. Consult the individual source notices for authorship and reuse terms.
