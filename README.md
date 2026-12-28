# 3S Smart Battery Management System (BMS)

A custom-designed 3S Lithium-Ion Battery Management System built around the **BQ76920 battery monitor and protection IC** and **Raspberry Pi Zero 2 W**. The project integrates individual cell voltage monitoring, battery protection circuitry, charge/discharge MOSFET control, external temperature sensing and a graphical TFT touchscreen interface.

The project focuses on developing a custom BMS PCB that combines battery monitoring and protection hardware with a Raspberry Pi-based monitoring and user interface system.

---

## Project Overview

This project involves the hardware design and PCB development of a smart Battery Management System for a 3-series Lithium-Ion battery pack.

The system uses the Texas Instruments BQ76920 as its battery monitoring and protection IC. The Raspberry Pi Zero 2 W acts as the main controller, communicating with the BQ76920 through I²C and managing the graphical user interface.

The board also incorporates external NTC temperature sensors and a 2.4-inch SPI TFT touchscreen for displaying battery parameters and charging information.

**Project Type:** Custom Embedded Hardware / Battery Management System  
**Battery Configuration:** 3S Lithium-Ion  
**Battery Monitoring IC:** BQ76920  
**Main Controller:** Raspberry Pi Zero 2 W  
**Display:** 2.4-inch SPI TFT Touchscreen  
**PCB Design Software:** KiCad  
**Design Status:** Hardware design and PCB development

---

## Key Features

- 3S Lithium-Ion battery monitoring and protection.
- BQ76920 battery monitoring and protection IC.
- Individual cell voltage monitoring.
- Overvoltage and undervoltage protection.
- Overcurrent and short-circuit protection support.
- Dedicated charge and discharge MOSFET control.
- Back-to-back MOSFET power-path arrangement.
- Raspberry Pi Zero 2 W as the main controller.
- I²C communication between the BQ76920 and Raspberry Pi.
- External NTC temperature monitoring.
- 2.4-inch SPI TFT touchscreen interface.
- ILI9341 TFT display controller.
- XPT2046 touchscreen controller.
- Shared SPI communication bus for display and touch.
- Dedicated battery cell sensing connector.
- Custom battery monitoring and protection PCB.
- Separate battery power and cell-sensing connections.

---

## Hardware Architecture

### 1. Battery Monitoring and Protection IC

**BQ76920**

The BQ76920 from Texas Instruments serves as the primary battery monitoring and protection IC.

Key functions:

- Individual cell voltage measurement.
- Monitoring of a 3S Lithium-Ion battery pack.
- Cell overvoltage detection.
- Cell undervoltage detection.
- Overcurrent protection.
- Short-circuit protection.
- Charge and discharge FET control outputs.
- I²C communication with the main controller.
- Battery protection monitoring.

The BQ76920 provides the battery monitoring and protection functionality, while the Raspberry Pi handles data processing and user interface operations.

### 2. Main Controller

**Raspberry Pi Zero 2 W**

The Raspberry Pi Zero 2 W acts as the main processing and display controller.

Key hardware features:

- Quad-core 64-bit ARM Cortex-A53 processor.
- 2.4 GHz wireless connectivity.
- 40-pin GPIO header.
- I²C communication interface.
- SPI communication interface.
- UART communication interface.
- USB connectivity.
- Raspberry Pi OS support.

Responsibilities:

- Communicating with the BQ76920 through I²C.
- Reading battery monitoring information.
- Processing temperature sensor measurements through an external ADC.
- Managing the TFT touchscreen.
- Displaying battery parameters and charging information.
- Handling user interface operations.

### 3. Battery Cell Sensing

The system uses a dedicated cell-sensing connector to connect the individual battery cell voltage points to the BQ76920 monitoring circuit.

For the 3S battery configuration, the sensing connections include:

- Battery positive (B+).
- Cell 2 and cell 3 junction.
- Cell 1 and cell 2 junction.
- Battery negative (B−).

The cell sensing network incorporates filtering components to support stable voltage measurement.

### 4. Charge and Discharge Control

**Back-to-Back MOSFET Configuration**

The battery power path incorporates back-to-back MOSFETs controlled through the BQ76920 charge and discharge control outputs.

Functions:

- Charge-path control.
- Discharge-path control.
- Battery disconnection during protection conditions.
- Controlled battery power-path switching.

The main battery current path is kept separate from the low-current cell-sensing connections.

### 5. Temperature Monitoring

**External NTC Thermistors**

The system incorporates three external NTC temperature sensors for battery temperature monitoring.

The NTC sensors provide temperature-dependent resistance values.

Their analogue voltage signals require an external ADC interface before being read by the Raspberry Pi.

The temperature measurements can be used for battery temperature display and temperature-related protection logic.

---

## Communication Interfaces

### BQ76920 I²C Interface

The BQ76920 communicates with the Raspberry Pi Zero 2 W through the I²C interface.

| **Signal** | **Raspberry Pi GPIO** | **Physical Pin** |
|---|---|---|
| SDA | GPIO2 | 3 |
| SCL | GPIO3 | 5 |
| GND | GND | 6 |

The interface is used to retrieve battery monitoring information and communicate with the battery monitoring IC.

### TFT Display Interface

**2.4-inch SPI TFT Touchscreen**

The display module uses the ILI9341 controller and XPT2046 touchscreen controller.

Display specifications:

- Display size: 2.4 inches.
- Resolution: 240 × 320 pixels.
- Display controller: ILI9341.
- Touch controller: XPT2046.
- Communication: SPI.

The LCD and touchscreen share the same SPI communication bus while maintaining separate chip-select signals.

**Display and Touch Connections**

| **Display Signal** | **Function** |
|---|---|
| CLK | SPI clock |
| MOSI | SPI data input |
| MISO | SPI data output |
| CS | LCD chip select |
| DC | Data/command selection |
| RESET | Display reset |
| LED | Backlight control |

**Touchscreen Connections**

| **Touch Signal** | **Function** |
|---|---|
| T_CLK | SPI clock |
| T_DIN | SPI data input |
| T_DO | SPI data output |
| T_CS | Touch controller chip select |
| T_IRQ | Touch interrupt |

The LCD and touchscreen share the SPI clock, MOSI and MISO signals.

### Temperature Sensor Interface

Three external NTC thermistors are incorporated into the temperature monitoring section.

The analogue signals are intended to be measured through an external ADC connected to the Raspberry Pi.

---

## Battery Configuration

The system is designed for a 3-series Lithium-Ion battery pack.

| **Parameter** | **Specification** |
|---|---|
| Battery chemistry | Lithium-Ion |
| Configuration | 3S |
| Number of cells | 3 |
| Nominal cell voltage | 3.7 V |
| Nominal pack voltage | 11.1 V |
| Maximum cell voltage | 4.2 V |
| Fully charged pack voltage | 12.6 V |
| Battery monitoring IC | BQ76920 |

The actual battery capacity and permissible current depend on the selected 18650 cell specifications.

---

## Power Management

The BMS incorporates separate battery monitoring, controller and power-path sections.

Power-related design considerations include:

- Battery pack input.
- Individual cell voltage sensing.
- BQ76920 supply and monitoring circuitry.
- Charge and discharge MOSFET power path.
- Raspberry Pi power supply.
- TFT display power supply.
- External NTC sensor connections.
- Local decoupling and filtering capacitors.

**Charging Regulation**

The BQ76920 provides battery monitoring and protection functions; it does not independently regulate the charging process.

A dedicated 3S Lithium-Ion CC/CV charging circuit is required to charge the battery pack safely to 12.6 V.

The charger, battery protection circuitry and MOSFET power path must be designed to work together.

---

## PCB Design

The PCB is being developed using KiCad.

The design integrates the battery monitoring IC, protection circuitry, MOSFET power path, Raspberry Pi interface and display connector.

PCB design considerations:

- Battery cell sensing connections.
- Cell voltage filtering network.
- BQ76920 monitoring circuitry.
- Charge and discharge MOSFET arrangement.
- High-current battery power routing.
- Raspberry Pi Zero 2 W interface.
- TFT touchscreen connector.
- External NTC sensor connectors.
- Power supply and decoupling circuits.
- Ground copper zones.
- Thermal relief and solid copper connections.
- Electrical clearance and design rule verification.

The PCB layout is being developed with attention to separating sensitive cell-sensing signals from high-current battery power paths.

---

## Main Components

| **Component** | **Part Number / Model** | **Function** |
|---|---|---|
| Battery Monitoring IC | BQ76920 | Cell monitoring and protection |
| Main Controller | Raspberry Pi Zero 2 W | Main processing and display control |
| TFT Display | 2.4-inch SPI TFT | Graphical interface |
| Display Controller | ILI9341 | LCD control |
| Touch Controller | XPT2046 | Touch input |
| Temperature Sensors | NTC Thermistors | Battery temperature sensing |
| Power Switching | Back-to-back MOSFETs | Charge/discharge path control |
| Battery Cells | 18650 Li-ion | Energy storage |
| External ADC | To be finalized | NTC analogue measurement |

---

## Future Improvements

- Complete PCB layout and fabrication.
- Assemble the BMS hardware.
- Establish BQ76920 and Raspberry Pi communication.
- Implement individual cell voltage monitoring.
- Integrate three NTC temperature sensors.
- Develop the graphical battery monitoring dashboard.
- Implement touchscreen interaction.
- Display individual cell voltage and pack voltage.
- Integrate charging status visualization.
- Test charge and discharge protection functions.
- Perform current, voltage and thermal validation.
- Complete hardware integration and testing.

---

## Disclaimer

This project represents a custom-designed Lithium-Ion Battery Management System intended for educational and hardware development purposes.

A completed schematic or PCB layout does not establish that the hardware has been manufactured, electrically validated or safety-certified.

Battery charging, MOSFET control, current ratings, cell-sensing connections and protection thresholds must be verified before connecting an actual battery pack.

Lithium-Ion batteries can cause fire, injury or equipment damage if improperly designed or operated.

**This project is intended for hardware development, learning and experimentation.**

---

## Author

**Akash P**

Electronics and Communication Engineering

Hardware Design | Embedded Systems | PCB Design | Battery Management Systems
