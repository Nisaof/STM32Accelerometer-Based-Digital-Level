# STM32 Digital Spirit Level 📏💧
> **Precision in Every Tilt — Powered by STM32**


## 📖 Project Overview

**STM32-Accelerometer-Based-Digital-Level** is a precision digital leveling system designed using the **STM32F767ZI** microcontroller and the **LIS3DH** 3-axis accelerometer.

Unlike simple polling-based sensor applications, this project integrates **SPI communication with DMA (Direct Memory Access)** and an **interrupt-driven architecture**. This ensures high performance, non-blocking data transfers, and efficient CPU usage. Sensor data is calculated in real-time and displayed on a **0.96" SSD1306 OLED**.

---

## 🚀 Key Features

- **⚡ Interrupt-Based Data Acquisition:**  
  The CPU is not wasted on constant polling. The LIS3DH triggers an interrupt only when new data is ready.

- **🛠️ SPI + DMA Architecture:**  
  Sensor data is transferred via DMA channels without CPU overhead, boosting performance.

- **🧭 Real-Time Visualization:**  
  A clean graphical level interface on the OLED with a **2 Hz (500 ms)** refresh rate.

- **🔧 Smart Calibration:**  
  When the user button is pressed, the current orientation becomes the new **zero reference**.

- **🛡️ Safe Rendering / Clamping:**  
  Ensures graphics do not overflow beyond display boundaries.

---

## ⚙️ Hardware Used

- **Microcontroller:** STM32 Nucleo-144 (F767ZI)
- **Accelerometer:** LIS3DH MEMS Sensor (SPI Mode)
- **Display:** 0.96" SSD1306 OLED (I2C Mode)
- **IDE:** STM32CubeIDE

---

## 🔌 Pinout & Hardware Connections

Follow the wiring table below to run the system correctly.

### 1. LIS3DH Accelerometer (SPI Mode)

| LIS3DH Pin | STM32 Pin | Description |
|------------|-----------|-------------|
| **VCC** | 3.3V | Power |
| **GND** | GND | Ground |
| **CS** | **PB6 (D10)** | Chip Select |
| **SCL / SPC** | **PA5 (D13)** | SPI Clock |
| **SDO / MISO** | **PA6 (D12)** | Master In Slave Out |
| **SDA / MOSI** | **PA7 (D11)** | Master Out Slave In |
| **INT1** | **PF15 (D2)** | Data Ready Interrupt |

### 2. SSD1306 OLED Display (I2C Mode)

| OLED Pin | STM32 Pin | Description |
|----------|-----------|-------------|
| **VCC** | 3.3V | Power |
| **GND** | GND | Ground |
| **SCL** | **PB8 (D15)** | I2C Clock |
| **SDA** | **PB9 (D14)** | I2C Data |

### 3. User Input

- **Blue Button:** **PC13** → Used for calibration / reference reset.

### 4.Project Structure
Core/
  Src/
    main.c         
    ssd1306.c       
  Inc/
    main.h
    ssd1306.h
true_su.ioc         
README.md

### -Libraries & References
This project uses the following open-source libraries/tools:
STM32 HAL Library (STMicroelectronics)
afiskon/stm32-ssd1306 → SSD1306 OLED driver

## 💻 Setup & Running the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Nisaof/STM32-Accelerometer-Based-Digital-Level.git
