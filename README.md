# RPA-Based IoT Incident Lifecycle Management System

## Project Overview
An RPA-based automation prototype developed using UiPath to process simulated IoT event data, identify incidents, classify them based on severity, and generate structured Excel reports.

## Problem Statement
IoT devices generate continuous events, including abnormal sensor readings, device disconnections, low battery alerts, and communication failures. Managing and documenting these events manually can become repetitive and time-consuming.

This project automates the post-event incident documentation and reporting workflow.

## Technologies Used
- UiPath Studio
- Robotic Process Automation (RPA)
- Microsoft Excel
- VB.NET Expressions
- DataTable Operations

## Workflow
1. Read simulated IoT event records from Excel.
2. Process events using UiPath.
3. Identify incidents using predefined event classification rules.
4. Assign severity levels: Critical, High, and Medium.
5. Generate an automated Incident Register.
6. Calculate incident totals and severity-wise counts.
7. Generate an Incident Summary report in Excel.

## Incident Categories
- High Temperature
- High Humidity
- Low Battery
- Critical Battery
- Device Disconnection
- Sensor Error
- Communication Loss

## Output
The automation generates two Excel worksheets:

- **Incident_Register:** Contains classified incident records and their details.
- **Incident_Summary:** Displays the total number of incidents and severity-wise counts.
## Project Screenshots

### 1. UiPath Workflow
<img width="960" height="509" alt="image" src="https://github.com/user-attachments/assets/d842b413-b5a9-4d2e-8c65-bad41c1510f0" />

### 2. Execution Logs
<img width="960" height="509" alt="image" src="https://github.com/user-attachments/assets/7f25a207-0b54-4caf-a48a-2f9bcb813787" />

### 3. Incident Register
<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/b0265795-0e61-4e88-bf3f-78d3f72329b7" />

### 4. Incident Summary
<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/7c2bbdf3-dede-423e-b671-37b7ab8121ef" />

## Dataset
The project uses a simulated Excel dataset containing IoT device event records. No physical IoT hardware is connected.

## Project Scope
This is a prototype demonstrating how RPA can automate repetitive post-event incident documentation and reporting. It does not replace real-time IoT sensing, event generation, or device-level alert mechanisms.


