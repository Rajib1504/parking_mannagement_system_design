# 🚗 Comic-Con Event Parking Management - Database Architecture

## 📌 Project Overview
This repository contains the Entity-Relationship (ER) Diagram and Database Architecture for a large-scale, multi-zone event parking system designed for events like **Comic-Con India**. 

The system efficiently manages vehicle entries, physical parking spots, special access roles (VIP, Staff, Cosplayers), and complex billing structures, including dedicated tracking for **EV (Electric Vehicle) Charging sessions**.

## 📊 ER Diagram & Visuals

> **💡 View Interactive Board (Eraser.io):** [Click here to view the live ER Diagram](https://app.eraser.io/workspace/3DSH3QEAmOkKQtagibAq?origin=share)

### 🗺️ Database Schema Diagram
![Comic-Con Parking ER Diagram](https://i.ibb.co/GzCwSpG/diagram-export-4-9-2026-10-38-39-PM.png)

---

## 🏗️ Core Modules & Functionalities Implemented

### 1. Physical Infrastructure (Zones & Spots)
* **`zone`:** Maps out the physical layout of the parking facility (e.g., Level 1, Basement A) and its total levels.
* **`parking_spot`:** Tracks individual parking spaces. It includes smart features like `ev_support` (boolean) and `reserved_for` to handle special allocations (VIPs, Cosplayers with props, etc.). It maintains the current `status` (occupied/available/maintenance).

### 2. Vehicle & Access Management
* **`vehicle_category`:** A master catalog defining vehicle types (Bike, Car, SUV) and their respective `hourly_rate`.
* **`vehicle`:** Registers the vehicles entering the facility using a unique `license_plate`. It tracks the `owner_role` to apply logic for VIPs or staff members.

### 3. Core Action: Parking Sessions & Ticketing
* **`parking_sessions`:** The heart of the system. Instead of updating spots directly with vehicle data, a *Session* is created. This acts as a logbook, recording `entry_time` and `exit_time` for historic tracking.
* **`parking_ticket`:** Generated securely when a session starts, holding a unique barcode/ticket number for exit scanning.

### 4. ⚡ Advanced Feature: EV Charging Integration
* **`ev_charging_sessions`:** A dedicated table to track EV vehicles that plug into charging stations. It records `units_consumed` and calculates the `total_charging_cost` independently from the parking duration.

### 5. Billing & Payments
* **`payment`:** Handles the final exit billing. It provides a clean bill breakdown by separating `parking_fee` (based on time & vehicle category) and `ev_charging_fees` (from the EV charging session) to calculate the `total_amount`.

---

## 🧠 Key Architectural Decisions & Thought Process

1. **Separation of State vs. Logbook:** The `parking_spot` table holds the *current state* (is it empty right now?), while the `parking_sessions` table acts as a *historical logbook*. This allows the system to know exactly how many times Spot A-12 was used throughout the 3-day event.
   
2. **Dynamic Master Tables instead of ENUMs:**
   Vehicle categories are kept in a separate table instead of hardcoded ENUMs. This allows the event organizers to easily introduce new pricing tiers or vehicle types (e.g., Food Trucks) without altering the database schema.

3. **Strict 3NF Normalization:**
   The `payment` table is intentionally **not** directly linked to the `ev_charging_sessions` table to prevent transitive dependency. The backend efficiently resolves the charging costs through the shared `session_id`, keeping the database relational chains clean and strictly normalized.

---
*Designed & Architected for scalable event management systems.* 🚀