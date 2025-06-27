AS6501 SPI Interface Library for Arduino
A lightweight C++ class for interfacing the AS6501 Time-to-Digital Converter (TDC) over SPI on Arduino‐compatible platforms. This library handles all low‐level SPI transactions, configuration register management, and single/dual‐channel measurement sequencing.

Features
Power‐on reset and measurement initialization

Read/write single configuration registers or bulk configure all 17 bytes

Automatic configuration verification with optional retry loop

Single‐channel (STOPA only) and dual‐channel (STOPA + STOPB) modes

Read 24-bit reference and stop times

Works with any SPIClass instance (e.g., VSPI, HSPI, FSPI on ESP32)

Configurable SPI clock up to 50 MHz, MSB‐first, MODE0

Installation
Copy AS6501_SPI_Class.h and AS6501_SPI_Class.cpp into your Arduino project’s libraries/AS6501/ folder.

Include the header:

cpp
#include <AS6501_SPI_Class.h>
Ensure SPI is initialized (SPI.begin() or board‐specific SPI begin).

Usage
1. Instantiate the Class
cpp
// Using FSPI on ESP32‐S3: SCK=12, MISO=13, MOSI=11, CS=10
SPIClass fspi(FSPI);
fspi.begin(12, 13, 11, 10);

AS6501 tdc(10, fspi);  // CS pin 10, using fspi instance
2. Reset and Configure
cpp
tdc.powerOnReset();               // Issue power-on reset
tdc.configureDualChannel();       // or tdc.configureSingleChannel()
Serial.printf("Present=%d Mode=%s\n",
              tdc.isPresent(),
              tdc.isDualMode() ? "dual" : "single");
3. Read Measurements
cpp
void loop() {
  delay(100);

  // Channel A
  uint32_t refA  = tdc.readResult(AS6501::RES_REFID_A3);
  uint32_t stopA = tdc.readResult(AS6501::RES_TSTOP_A3);

  // Channel B (if dual mode)
  uint32_t refB  = tdc.readResult(AS6501::RES_REFID_B3);
  uint32_t stopB = tdc.readResult(AS6501::RES_TSTOP_B3);

  Serial.printf("A: REF=%lu TSTOP=%lu | B: REF=%lu TSTOP=%lu\n",
                refA, stopA, refB, stopB);
}
API Reference
Constructor
cpp
AS6501(uint8_t csPin, SPIClass& spi);
csPin: Chip‐select GPIO

spi: Reference to an SPIClass instance

Status
cpp
bool isPresent();
bool isDualMode();
Core Operations
cpp
void powerOnReset();        // Sends PWR reset opcode + 5 ms delay
void initMeasurement();     // Sends INIT opcode + 1 ms delay
void sendOpcode(uint8_t);   // Send any single‐byte opcode
Register Access
cpp
void writeRegister(uint8_t addr, uint8_t val);
uint8_t readRegister(uint8_t addr);
void writeConfig(const uint8_t cfg[17]);     // Bulk write all config registers
bool verifyConfig(const uint8_t cfg[17]);    // Bulk read & compare; sets isPresent()
Mode Configuration
cpp
bool configureSingleChannel();  // STOPA only
bool configureDualChannel();    // STOPA + STOPB
Measurement Read-Back
cpp
uint32_t readResult(uint8_t baseAddr);
Reads a 24-bit value starting at baseAddr (e.g., RES_REFID_A3, RES_TSTOP_A3, etc.)

Custom Configuration Arrays
Define two 17-byte arrays (cfgSingle[], cfgDual[]) in your .h to tailor timing, thresholds, and filtering. The library examples assume these are declared in AS6501_SPI_Class.h.

Example
See Example.ino in this repo for a complete end‐to‐end demonstration on an ESP32‐S3.

Contributing
Fork the repository

Create a feature branch

Submit pull requests with clear descriptions and tested code

License
MIT © Huzefa T. 2025.
