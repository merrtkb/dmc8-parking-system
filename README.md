# Smart Parking Lot System (DMC8)

This project simulates a smart parking lot system using the DMC8 microprocessor and the DEEDS digital circuit simulator.

## Project Overview
A master–slave architecture is used:
- The **Master processor** detects vehicle entry and exit using push buttons.
- The **Slave processor** displays the vehicle count on a 7-segment display and controls LED indicators.

## Parking Status Indicators
- 🟢 Green LED: Vehicle count < 5
- 🟡 Yellow LED: Vehicle count between 5–9
- 🔴 Red LED (blinking): Vehicle count ≥ 10

## Technologies & Tools
- DMC8 Microprocessor
- DEEDS Digital Circuit Simulator
- Assembly Language

## Folder Structure
- deeds/ → DEEDS circuit file
- master/ → Master processor code
- slave/ → Slave processor code
- report/ → Final project report (PDF)

## How to Run
1. Open DEEDS
2. Load `deeds/CircuitN.pbs`
3. Load master and slave `.mc8` codes into their respective processors
4. Run the simulation