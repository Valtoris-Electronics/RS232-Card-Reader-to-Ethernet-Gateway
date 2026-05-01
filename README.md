# Networked Card Reader Solution (RS232 to Ethernet)

This repository provides technical references for bridging legacy RS232-based RFID/IC card readers to modern TCP/IP networks. 

## 1. Hardware Requirements
To replicate this setup, you will need:
*   [Valtoris 1CH-RS232/485/422-ETH Gateway](https://valtoris.com/product/ethernet-serial-converter-rs232-485-422/)) (Industrial Grade)
*   RS232 Resident ID Card Reader
*   DC 9-24V Power Supply<img width="1342" height="768" alt="A VALTORIS Serial Device Server connected to an ID card reader" src="https://github.com/user-attachments/assets/baa4e343-a09f-478c-8ab5-85784fee5afd" />


## 2. Configuration Parameters
Default Gateway Settings:
- IP: `192.168.1.200`
- Port: `502` (Modbus TCP) or `4196` (Transparent)
- Login Key: `666666`

## 3. Modbus-to-JSON Payload Example
The gateway can automatically wrap serial data into structured JSON:
```json
{
  "device_id": "VAL-9EE2CFF1",
  "data_type": "RFID_READ",
  "card_hex": "01 03 02 01 82 38 c1",
  "timestamp": "2026-05-02"
}
