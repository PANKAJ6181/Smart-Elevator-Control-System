# LiftGrid Smart Elevator Control System — ER Diagram

## Overview

This project presents the Entity-Relationship (ER) diagram for a smart elevator control platform developed for large commercial buildings such as corporate towers, malls, airports, hospitals, and residential complexes.

The system manages multiple buildings, elevators, floor requests, ride assignments, maintenance tracking, and ride history logging to ensure safe and efficient elevator operations.

---

## ER Diagram

Diagram db

<img src="ER-Diagram.png" width="900">

---

## Main Entities

- Buildings
- Floors
- Elevator Shafts
- Elevators
- Elevator Floor Service
- Floor Requests
- Ride Assignments
- Ride Logs
- Elevator Status
- Maintenance Records

---

## Key Relationships

- One **building** contains many **floors**
- One **building** contains many **elevators**
- One **elevator shaft** contains one **elevator**
- One **elevator** can serve multiple **floors**
- One **floor** can be served by multiple **elevators**
- One **floor request** is assigned to one **elevator**
- One **elevator** completes many **rides**
- One **elevator** can have multiple **maintenance records**
- Elevator status is tracked separately from configuration data

---

## System Flow

User presses button → Floor request created → Elevator assigned → Ride completed → Ride logged

---

## Project Structure

```
liftgrid-elevator-system/
│
├── ER-Diagram.png
└── README.md
```
