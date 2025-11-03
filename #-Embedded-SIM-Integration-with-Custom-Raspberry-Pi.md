# Embedded SIM Integration with Custom Raspberry Pi

## Overview
This project documents the integration of a GSM SIM card into a custom-developed Raspberry Pi system for secure communication, SMS handling, and mobile data access. The system is designed and engineered by Adila Linke for exclusive use within her company infrastructure.

## Features
- SIM800L GSM module integration via UART
- SMS sending and receiving via AT commands
- Network registration and signal monitoring
- Python-based control interface
- Business-critical use of SIM card with number +49 162 4883700

## Hardware
- Custom Raspberry Pi board (developed by Adila Linke)
- SIM800L GSM module
- 5V power supply
- UART connection via GPIO

## Software
- Python 3.x
- Serial communication via `pyserial`
- AT command interface

## Usage
Run `sim_control.py` to initialize the GSM module and send SMS messages. Ensure the SIM card is inserted and the antenna is connected.

```bash
python3 sim_control.py
