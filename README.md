# IIoT Sorting Machine with Machine-Wear Prediction

*An Industrial-IoT conveyor that sorts by size and predicts machine wear.*

## Overview

An IIoT conveyor system that automatically sorts objects by size and monitors machine condition for predictive maintenance. An ESP32 reads ultrasonic, DHT11 and current/voltage sensors and sends data via ESP-NOW to an ESP8266, which drives a solenoid piston to reject undersized items and shows readings locally. All data is logged to Firebase for remote monitoring and history.

**Tech & tools:** ESP32, ESP8266, ESP-NOW, Firebase, ultrasonic/DHT11/current sensors, IIoT, predictive maintenance.

## What's inside

- `docs/IIoT_Project_Report.docx` - full report (architecture, components, results)
- `docs/Proposal_*.docx` - project proposals
- `docs/first_submission/` - earlier submission docs + presentation

## How to use

1. Read the report for the full hardware/data architecture (ESP32 -> ESP-NOW -> ESP8266 -> Firebase).
2. Recreate the wiring for the ultrasonic, DHT11 and current/voltage sensors and the solenoid driver.
3. Add your Firebase credentials and flash the ESP firmware (see notes below).

## Status & notes

**The ESP32/ESP8266 firmware is not in the original archive** - this repo currently documents the system. I'll add the source sketches here once recovered.

---

*By Salma Farid — Mechatronics & Robotics Engineering, BUE / LSBU. This is coursework/graduation work shared as a portfolio; I'll keep refining it.*
