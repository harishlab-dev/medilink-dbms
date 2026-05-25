# MediLink – Healthcare Database Management System

## Overview

MediLink is a modern healthcare database management system developed as a group project for the MIS205 Database Management Systems course.

The project demonstrates the practical implementation of core DBMS concepts through a real-world healthcare management application. The system integrates a relational database with a Flask backend and a professional frontend interface to perform real-time CRUD operations and relational query processing.

MediLink manages:

- Patients
- Doctors
- Hospitals
- Appointments
- Prescriptions
- Medicines
- Availability Slots

The project focuses primarily on:
- Database Design
- ER Modeling
- Relational Schema
- SQL Operations
- Functional Dependencies
- Normalization
- Relational Query Processing

The frontend and backend were developed to visualize and demonstrate the working of the database system in a practical and professional way.

---

# Features

## Patient Management
- Add new patients
- Update patient information
- Delete patient records
- View all patients

## Doctor Management
- Manage doctor records
- Store specialization details
- Associate doctors with hospitals

## Hospital Management
- Store hospital details
- Manage hospital locations

## Appointment Management
- Schedule appointments
- View appointments
- Connect patients and doctors

## Prescription Management
- Create prescriptions
- Store treatment details

## Medicine Management
- Maintain medicine records
- Link medicines with prescriptions

## Availability Slot Management
- Manage doctor availability schedules

## Reports & Relational Queries
- JOIN queries
- Aggregation queries
- Relational data reports
- Subqueries

---

# Technologies Used

| Component | Technology |
|---|---|
| Frontend | Next.js + Tailwind CSS |
| Backend | Flask |
| Database | SQLite |
| API Testing | Thunder Client |
| Database Tool | DBeaver |
| Version Control | Git & GitHub |

---

# Database Design

The database was designed using ER/EER modeling principles and transformed into a relational schema.

The design includes:
- Primary Keys
- Foreign Keys
- Referential Integrity
- Constraints
- Relationships between entities

---

# ER Diagram Entities

The following entities were implemented:

- Patient
- Doctor
- Hospital
- Appointment
- Prescription
- Medicine
- Availability_Slot
- Contain

---

# Functional Dependencies

## Example Functional Dependencies

patient_id → patient_name, email, gender, date_of_birth
doctor_id → doctor_name, specialization, hospital_id
appointment_id → patient_id, doctor_id, appointment_date

# Normalization

The database schema was normalized to improve efficiency and maintain consistency.

## Normal Forms Applied

### First Normal Form (1NF)
- Removed repeating groups
- Ensured atomic attributes

### Second Normal Form (2NF)
- Removed partial dependencies

### Third Normal Form (3NF)
- Removed transitive dependencies
- Reduced redundancy

---

# Referential Integrity

Foreign key constraints were implemented to maintain consistency between related tables.

## Examples
- Appointment references Patient and Doctor
- Doctor references Hospital
- Prescription references Appointment

---

# SQL Features Implemented

## DDL Operations
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL constraints

## DML Operations
- INSERT
- UPDATE
- DELETE
- SELECT

## Advanced Queries
- JOIN queries
- GROUP BY queries
- Aggregate functions
- Subqueries

---

# CRUD Operations

The system supports complete CRUD functionality:

| Operation | Description |
|---|---|
| Create | Insert new records |
| Read | Retrieve records |
| Update | Modify existing data |
| Delete | Remove records |

## CRUD Operations Implemented For
- Patients
- Doctors
- Hospitals
- Appointments
- Medicines
- Prescriptions

---

# Project Structure

```t\
medilink/
│
├── backend/
│   ├── app.py
│   ├── medilink.db
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── app/
│
├── sql/
│   ├── schema.sql
│   ├── sample_data.sql
│
├── README.md

