# MySQL---Railway-Reservation-System
# Railway Reservation System (MySQL 8.x)

A relational database project built with **MySQL 8.x** to manage passengers, trains, travel classes, class-wise seat inventory and fares, ticket reservations, and payments. Designed around a normalized six-table schema with data integrity constraints, reporting views, stored procedures, and event-driven triggers.

---

## Table of Contents

1. [Introduction & Main Goal](#1-introduction--main-goal)
2. [Business Requirements & Rules](#2-business-requirements--rules)
3. [Database Schema & ER Model](#3-database-schema--er-model)
4. [Repository Structure](#4-repository-structure)
5. [Setup & Execution Guide](#5-setup--execution-guide)
6. [Database DDL, Triggers, Data, Operations, Queries, Views & Procedures](#6-database-ddl-triggers-data-operations-queries-views--procedures)
7. [Verification & Testing Checklist](#7-verification--testing-checklist)
8. [Scope & Future Enhancements](#8-scope--future-enhancements)

---

## 1. Introduction & Main Goal

### Introduction
The **Railway Reservation System** models how passenger train tickets, seat availability across travel classes, fare configurations, bookings, and payment states work together in a relational database. Instead of relying on loosely coupled tables or manual seat tracking, the database uses primary keys, foreign keys, `UNIQUE` rules, `CHECK` constraints, views, stored procedures, and triggers to maintain consistency.

### Main Goal
The main goal of this project is to build a structured, normalized **MySQL 8.x** database that handles train schedules, multi-class seat inventory, ticket bookings, and payment tracking while automatically blocking bookings on cancelled trains or oversold classes and keeping booking, seat, and payment statuses synchronized.

---

## 2. Business Requirements & Rules

### Functional Modules
* **Passenger Module:** Register, view, and manage passenger records.
* **Train Module:** Store train numbers, names, source/destination stations, timings, and operating status (`ACTIVE`, `DELAYED`, `CANCELLED`).
* **Travel Class Module:** Maintain standard classes (such as `SL`, `3A`, `2A`, `1A`, `CC`) and base fare values.
* **Train-Class Fare Module:** Map trains to travel classes (`M:N` resolved via junction table) along with `total_seats`, `available_seats`, and `fare_amount`.
* **Booking Module:** Create reservations with unique PNR numbers, track journey dates and ticket counts, and update or cancel bookings (`PENDING`, `CONFIRMED`, `WAITLISTED`, `CANCELLED`).
* **Payment Module:** Track payment amounts, payment methods (`CASH`, `UPI`, `CARD`, `NET_BANKING`), payment dates, and payment statuses (`PENDING`, `PAID`, `FAILED`, `REFUNDED`).

### Core Business Rules
* Every passenger must be registered before creating a booking.
* A passenger can place multiple bookings, and each booking belongs to one passenger.
* A train can operate multiple travel classes, and a travel class can be offered on multiple trains (`M:N` resolved via `Train_Class_Fare`).
* Every booking references one passenger, one train, and one travel class, and has a unique `pnr_number`.
* Each booking has a `1:1` relationship with a `Payment` record (`booking_id` is `UNIQUE` in `Payment`).
* Bookings cannot be placed on a `CANCELLED` train, for an unmapped train-class pair, or when `available_seats < num_tickets`.
* Creating a booking deducts `num_tickets` from `available_seats` and creates a `PENDING` payment record.
* Updating a payment status to `PAID` automatically marks a non-cancelled booking as `CONFIRMED`.
* Cancelling a `PENDING` or `CONFIRMED` booking automatically restores `num_tickets` to `available_seats`.

---

## 3. Database Schema & ER Model

### Entities & Relationships
The schema consists of **6 tables**:

* `Passenger` (`passenger_id` PK, `full_name`, `age`, `gender`, `phone` UNIQUE, `email` UNIQUE, `city`, `registered_date`)
* `Train` (`train_no` PK, `train_name`, `source_station`, `destination_station`, `departure_time`, `arrival_time`, `train_status`)
* `Travel_Class` (`class_id` PK, `class_code` UNIQUE, `class_name`, `base_fare`)
* `Train_Class_Fare` (`train_class_id` PK, `train_no` FK, `class_id` FK, `total_seats`, `available_seats`, `fare_amount`)
* `Booking` (`booking_id` PK, `pnr_number` UNIQUE, `passenger_id` FK, `train_no` FK, `class_id` FK, `journey_date`, `booking_date`, `num_tickets`, `total_amount`, `booking_status`)
* `Payment` (`payment_id` PK, `booking_id` FK UNIQUE, `amount`, `payment_date`, `payment_method`, `payment_status`)

### Cardinalities
* `PASSENGER 1 : M BOOKING`
* `TRAIN 1 : M BOOKING`
* `TRAVEL_CLASS 1 : M BOOKING`
* `TRAIN 1 : M TRAIN_CLASS_FARE`
* `TRAVEL_CLASS 1 : M TRAIN_CLASS_FARE`
* `TRAIN M : N TRAVEL_CLASS` (resolved via junction table `TRAIN_CLASS_FARE`)
* `BOOKING 1 : 1 PAYMENT`

*(If you include ER diagram images in your repository, link them here, e.g., `![ER Model](er_model.png)`.)*

---

## 4. Repository Structure

```text
railway-reservation-system-mysql/
├── README.md
├── railway_reservation_system.sql   # Complete DDL, triggers, seed data, operations, queries, views & procedures
├── er_diagram_overview.png          # Block-style ER diagram (optional)
├── er_diagram_chen.png              # Chen-style ER diagram (optional)
└── railway_reservation_system_project.pdf  # Project report (optional)
```

---

## 5. Setup & Execution Guide

1. Install and start **MySQL Server 8.x** along with **MySQL Workbench** or the `mysql` CLI.
2. Open `railway_reservation_system.sql` (or copy the SQL script in Section 6 below).
3. Execute the script sequentially from top to bottom so tables, triggers, sample data, views, and stored procedures are created cleanly.

```bash
mysql -u root -p < railway_reservation_system.sql
```

---

## 6. Database DDL, Triggers, Data, Operations, Queries, Views & Procedures

### 6.1 Database & Table Creation (DDL)

```sql
DROP DATABASE IF EXISTS RailwayReservationDB;
CREATE DATABASE RailwayReservationDB;
USE RailwayReservationDB;

-- 1. PASSENGER
CREATE TABLE Passenger (
    passenger_id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    gender VARCHAR(15) NOT NULL,
    phone VARCHAR(15) NOT NULL UNIQUE,
    email VARCHAR(100) UNIQUE,
    city VARCHAR(50) NOT NULL,
    registered_date DATE DEFAULT (CURRENT_DATE),
    CHECK (age > 0 AND age <= 120),
    CHECK (gender IN ('MALE', 'FEMALE', 'OTHER'))
);

-- 2. TRAIN
CREATE TABLE Train (
    train_no INT PRIMARY KEY,
    train_name VARCHAR(100) NOT NULL,
    source_station VARCHAR(60) NOT NULL,
    destination_station VARCHAR(60) NOT NULL,
    departure_time TIME NOT NULL,
    arrival_time TIME NOT NULL,
    train_status VARCHAR(20) DEFAULT 'ACTIVE',
    CHECK (source_station <> destination_station),
    CHECK (train_status IN ('ACTIVE', 'DELAYED', 'CANCELLED'))
);

-- 3. TRAVEL_CLASS
CREATE TABLE Travel_Class (
    class_id INT PRIMARY KEY AUTO_INCREMENT,
    class_code VARCHAR(10) NOT NULL UNIQUE,
    class_name VARCHAR(50) NOT NULL,
    base_fare DECIMAL(10, 2) NOT NULL,
    CHECK (base_fare > 0)
);

-- 4. TRAIN_CLASS_FARE (Junction table resolving M:N between Train and Travel_Class)
CREATE TABLE Train_Class_Fare (
    train_class_id INT PRIMARY KEY AUTO_INCREMENT,
    train_no INT NOT NULL,
    class_id INT NOT NULL,
    total_seats INT NOT NULL,
    available_seats INT NOT NULL,
    fare_amount DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (train_no) REFERENCES Train (train_no),
    FOREIGN KEY (class_id) REFERENCES Travel_Class (class_id),
    UNIQUE (train_no, class_id),
    CHECK (total_seats > 0),
    CHECK (available_seats >= 0 AND available_seats <= total_seats),
    CHECK (fare_amount > 0)
);

-- 5. BOOKING
CREATE TABLE Booking (
    booking_id INT PRIMARY KEY AUTO_INCREMENT,
    pnr_number VARCHAR(15) NOT NULL UNIQUE,
    passenger_id INT NOT NULL,
    train_no INT NOT NULL,
    class_id INT NOT NULL,
    journey_date DATE NOT NULL,
    booking_date DATE DEFAULT (CURRENT_DATE),
    num_tickets INT NOT NULL DEFAULT 1,
    total_amount DECIMAL(10, 2) NOT NULL,
    booking_status VARCHAR(20) DEFAULT 'PENDING',
    FOREIGN KEY (passenger_id) REFERENCES Passenger (passenger_id),
    FOREIGN KEY (train_no) REFERENCES Train (train_no),
    FOREIGN KEY (class_id) REFERENCES Travel_Class (class_id),
    CHECK (num_tickets > 0),
    CHECK (total_amount > 0),
    CHECK (booking_status IN ('PENDING', 'CONFIRMED', 'WAITLISTED', 'CANCELLED'))
);

-- 6. PAYMENT (1:1 with Booking via UNIQUE booking_id)
CREATE TABLE Payment (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    booking_id INT NOT NULL UNIQUE,
    amount DECIMAL(10, 2) NOT NULL,
    payment_date DATE,
    payment_method VARCHAR(30),
    payment_status VARCHAR(20) DEFAULT 'PENDING',
    FOREIGN KEY (booking_id) REFERENCES Booking (booking_id),
    CHECK (amount > 0),
    CHECK (payment_status IN ('PENDING', 'PAID', 'FAILED', 'REFUNDED')),
    CHECK (payment_method IS NULL OR payment_method IN ('CASH', 'UPI', 'CARD', 'NET_BANKING'))
);
```

### 6.2 Triggers

```sql
DELIMITER //

-- Trigger 1 (BEFORE INSERT): Validate train status, class mapping, and seat availability
CREATE TRIGGER ValidateBookingAvailability
BEFORE INSERT ON Booking
FOR EACH ROW
BEGIN
    DECLARE v_train_status VARCHAR(20);
    DECLARE v_avail_seats INT;

    SELECT train_status
    INTO v_train_status
    FROM Train
    WHERE train_no = NEW.train_no;

    IF v_train_status = 'CANCELLED' THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Cannot book tickets on a cancelled train';
    END IF;

    SELECT available_seats
    INTO v_avail_seats
    FROM Train_Class_Fare
    WHERE train_no = NEW.train_no
      AND class_id = NEW.class_id;

    IF v_avail_seats IS NULL THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Selected travel class is not mapped to this train';
    END IF;

    IF v_avail_seats < NEW.num_tickets THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Insufficient available seats for this booking';
    END IF;
END //

-- Trigger 2 (AFTER INSERT): Deduct available seats and create a PENDING payment record
CREATE TRIGGER AfterBookingCreated
AFTER INSERT ON Booking
FOR EACH ROW
BEGIN
    UPDATE Train_Class_Fare
    SET available_seats = available_seats - NEW.num_tickets
    WHERE train_no = NEW.train_no
      AND class_id = NEW.class_id;

    INSERT INTO Payment (booking_id, amount, payment_status)
    VALUES (NEW.booking_id, NEW.total_amount, 'PENDING');
END //

-- Trigger 3 (AFTER UPDATE on Payment): Auto-confirm booking when payment becomes PAID
CREATE TRIGGER ConfirmBookingAfterPayment
AFTER UPDATE ON Payment
FOR EACH ROW
BEGIN
    IF NEW.payment_status = 'PAID' AND OLD.payment_status <> 'PAID' THEN
        UPDATE Booking
        SET booking_status = 'CONFIRMED'
        WHERE booking_id = NEW.booking_id
          AND booking_status <> 'CANCELLED';
    END IF;
END //

-- Trigger 4 (AFTER UPDATE on Booking): Restore seats when a booking is CANCELLED
CREATE TRIGGER RestoreSeatsOnCancellation
AFTER UPDATE ON Booking
FOR EACH ROW
BEGIN
    IF NEW.booking_status = 'CANCELLED'
       AND OLD.booking_status IN ('PENDING', 'CONFIRMED') THEN
        UPDATE Train_Class_Fare
        SET available_seats = available_seats + OLD.num_tickets
        WHERE train_no = OLD.train_no
          AND class_id = OLD.class_id;
    END IF;
END //

DELIMITER ;
```

### 6.3 Sample Data & Verification

```sql
-- Passengers
INSERT INTO Passenger (full_name, age, gender, phone, email, city)
VALUES
    ('Aarav Sharma', 26, 'MALE', '9876500001', 'aarav@gmail.com', 'Hyderabad'),
    ('Ananya Reddy', 24, 'FEMALE', '9876500002', 'ananya@gmail.com', 'Secunderabad'),
    ('Karthik Nair', 31, 'MALE', '9876500003', 'karthik@gmail.com', 'Bengaluru'),
    ('Divya Rao', 28, 'FEMALE', '9876500004', 'divya@gmail.com', 'Chennai'),
    ('Rohan Verma', 35, 'MALE', '9876500005', 'rohan@gmail.com', 'Hyderabad');

-- Trains
INSERT INTO Train (train_no, train_name, source_station, destination_station, departure_time, arrival_time, train_status)
VALUES
    (12723, 'Telangana Express', 'Hyderabad', 'New Delhi', '06:00:00', '10:30:00', 'ACTIVE'),
    (12760, 'Charminar Superfast', 'Hyderabad', 'Chennai', '18:05:00', '07:15:00', 'ACTIVE'),
    (12785, 'Kacheguda Express', 'Hyderabad', 'Bengaluru', '19:15:00', '06:45:00', 'ACTIVE'),
    (17005, 'Hyderabad Express', 'Secunderabad', 'Visakhapatnam', '20:10:00', '08:20:00', 'DELAYED');

-- Travel Classes
INSERT INTO Travel_Class (class_code, class_name, base_fare)
VALUES
    ('SL', 'Sleeper Class', 450.00),
    ('3A', 'AC 3 Tier', 1150.00),
    ('2A', 'AC 2 Tier', 1650.00),
    ('1A', 'AC First Class', 2800.00);

-- Train-Class-Fare Mappings
INSERT INTO Train_Class_Fare (train_no, class_id, total_seats, available_seats, fare_amount)
VALUES
    (12723, 1, 120, 120, 650.00),
    (12723, 2, 72, 72, 1650.00),
    (12723, 3, 48, 48, 2350.00),
    (12760, 1, 100, 100, 550.00),
    (12760, 2, 64, 64, 1450.00),
    (12785, 1, 110, 110, 500.00),
    (12785, 2, 64, 64, 1350.00),
    (12785, 4, 24, 24, 3400.00);

-- Initial Bookings (triggers deduct seats and create PENDING payment rows)
INSERT INTO Booking (pnr_number, passenger_id, train_no, class_id, journey_date, num_tickets, total_amount, booking_status)
VALUES
    ('PNR100001', 1, 12723, 2, '2026-12-05', 2, 3300.00, 'PENDING'),
    ('PNR100002', 2, 12760, 1, '2026-12-06', 1, 550.00, 'PENDING'),
    ('PNR100003', 3, 12785, 2, '2026-12-07', 2, 2700.00, 'PENDING'),
    ('PNR100004', 4, 12723, 1, '2026-12-08', 1, 650.00, 'PENDING');

-- Mark first three payments as PAID (trigger auto-confirms bookings 1, 2, and 3)
UPDATE Payment
SET payment_method = 'UPI',
    payment_date = '2026-11-28',
    payment_status = 'PAID'
WHERE booking_id IN (1, 2, 3);

-- Verify records
SHOW TABLES;
SELECT * FROM Passenger;
SELECT * FROM Train;
SELECT * FROM Travel_Class;
SELECT * FROM Train_Class_Fare;
SELECT * FROM Booking;
SELECT * FROM Payment;
```

### 6.4 Real-World Business Operations (DML)

```sql
-- Operation 1: Register a new passenger
INSERT INTO Passenger (full_name, age, gender, phone, email, city)
VALUES ('Sneha Kulkarni', 23, 'FEMALE', '9876500006', 'sneha@gmail.com', 'Hyderabad');

-- Operation 2: Add a new train
INSERT INTO Train (train_no, train_name, source_station, destination_station, departure_time, arrival_time, train_status)
VALUES (12806, 'Janmabhoomi Express', 'Secunderabad', 'Visakhapatnam', '06:15:00', '18:30:00', 'ACTIVE');

-- Operation 3: Add a new travel class (Chair Car)
INSERT INTO Travel_Class (class_code, class_name, base_fare)
VALUES ('CC', 'AC Chair Car', 700.00);

-- Operation 4: Map new train to classes and fares
INSERT INTO Train_Class_Fare (train_no, class_id, total_seats, available_seats, fare_amount)
VALUES
    (12806, 2, 72, 72, 1300.00),
    (12806, 5, 78, 78, 850.00);

-- Operation 5: Create a new ticket booking
INSERT INTO Booking (pnr_number, passenger_id, train_no, class_id, journey_date, num_tickets, total_amount)
VALUES ('PNR100005', 6, 12806, 5, '2026-12-10', 2, 1700.00);

-- Operation 6: Complete payment for booking 5 (auto-confirms booking 5)
UPDATE Payment
SET payment_method = 'CARD',
    payment_date = CURRENT_DATE,
    payment_status = 'PAID'
WHERE booking_id = 5;

-- Operation 7: Cancel booking 4 (trigger restores 1 seat on train 12723, class 1)
UPDATE Booking
SET booking_status = 'CANCELLED'
WHERE booking_id = 4;

-- Operation 8: Refund payment for cancelled booking 4
UPDATE Payment
SET payment_status = 'REFUNDED'
WHERE booking_id = 4;

-- Operation 9: Update train status to DELAYED
UPDATE Train
SET train_status = 'DELAYED'
WHERE train_no = 12785;

-- Operation 10: Update fare amount for a train-class mapping
UPDATE Train_Class_Fare
SET fare_amount = 1750.00
WHERE train_no = 12723 AND class_id = 2;
```

### 6.5 Filtering & JOIN Queries

```sql
-- Filtering Queries
SELECT * FROM Passenger WHERE city = 'Hyderabad';
SELECT * FROM Booking WHERE booking_status = 'CONFIRMED';
SELECT * FROM Train_Class_Fare WHERE fare_amount BETWEEN 500.00 AND 1800.00;
SELECT * FROM Passenger WHERE full_name LIKE 'A%';
SELECT * FROM Booking WHERE booking_status IN ('CONFIRMED', 'CANCELLED');
SELECT * FROM Payment WHERE payment_date IS NULL;

-- INNER JOIN: Passengers and their bookings
SELECT p.passenger_id, p.full_name, b.pnr_number, b.journey_date, b.total_amount, b.booking_status
FROM Passenger p
INNER JOIN Booking b ON p.passenger_id = b.passenger_id;

-- Three-table JOIN: Train, class, and seat availability
SELECT t.train_no, t.train_name, tc.class_code, tc.class_name, tcf.available_seats, tcf.fare_amount
FROM Train t
INNER JOIN Train_Class_Fare tcf ON t.train_no = tcf.train_no
INNER JOIN Travel_Class tc ON tcf.class_id = tc.class_id;

-- Multi-table JOIN: Full ticket and payment overview
SELECT b.pnr_number, p.full_name, t.train_name, tc.class_code,
       b.journey_date, b.num_tickets, b.total_amount, b.booking_status,
       pm.payment_method, pm.payment_status
FROM Booking b
INNER JOIN Passenger p ON b.passenger_id = p.passenger_id
INNER JOIN Train t ON b.train_no = t.train_no
INNER JOIN Travel_Class tc ON b.class_id = tc.class_id
INNER JOIN Payment pm ON b.booking_id = pm.booking_id;

-- LEFT JOIN: All passengers, including those without bookings
SELECT p.passenger_id, p.full_name, b.pnr_number, b.booking_status
FROM Passenger p
LEFT JOIN Booking b ON p.passenger_id = b.passenger_id;

-- LEFT JOIN: Trains with zero bookings
SELECT t.train_no, t.train_name, b.booking_id
FROM Train t
LEFT JOIN Booking b ON t.train_no = b.train_no
WHERE b.booking_id IS NULL;
```

### 6.6 Views

```sql
-- View 1: Passenger Booking Summary
CREATE OR REPLACE VIEW Passenger_Booking_View AS
SELECT
    b.booking_id,
    b.pnr_number,
    p.full_name AS passenger_name,
    p.phone,
    t.train_no,
    t.train_name,
    tc.class_code,
    b.journey_date,
    b.num_tickets,
    b.total_amount,
    b.booking_status
FROM Booking b
JOIN Passenger p ON b.passenger_id = p.passenger_id
JOIN Train t ON b.train_no = t.train_no
JOIN Travel_Class tc ON b.class_id = tc.class_id;

-- View 2: Train Seat & Fare Availability
CREATE OR REPLACE VIEW Train_Availability_View AS
SELECT
    t.train_no,
    t.train_name,
    t.source_station,
    t.destination_station,
    t.train_status,
    tc.class_code,
    tc.class_name,
    tcf.total_seats,
    tcf.available_seats,
    tcf.fare_amount
FROM Train t
JOIN Train_Class_Fare tcf ON t.train_no = tcf.train_no
JOIN Travel_Class tc ON tcf.class_id = tc.class_id;

-- View 3: Payment Ledger
CREATE OR REPLACE VIEW Payment_Summary_View AS
SELECT
    pm.payment_id,
    b.pnr_number,
    p.full_name AS passenger_name,
    pm.amount,
    pm.payment_method,
    pm.payment_status,
    pm.payment_date
FROM Payment pm
JOIN Booking b ON pm.booking_id = b.booking_id
JOIN Passenger p ON b.passenger_id = p.passenger_id;

SELECT * FROM Passenger_Booking_View;
SELECT * FROM Train_Availability_View;
SELECT * FROM Payment_Summary_View;
```

### 6.7 Stored Procedures (`IN`, `OUT`, `INOUT`)

```sql
DELIMITER //

-- Procedure 1 (IN): Fetch all bookings for a specific passenger
CREATE PROCEDURE GetPassengerBookings (
    IN p_passenger_id INT
)
BEGIN
    SELECT
        p.full_name,
        b.pnr_number,
        t.train_name,
        tc.class_code,
        b.journey_date,
        b.num_tickets,
        b.total_amount,
        b.booking_status
    FROM Passenger p
    JOIN Booking b ON p.passenger_id = b.passenger_id
    JOIN Train t ON b.train_no = t.train_no
    JOIN Travel_Class tc ON b.class_id = tc.class_id
    WHERE p.passenger_id = p_passenger_id;
END //

-- Procedure 2 (OUT): Return total confirmed revenue
CREATE PROCEDURE GetConfirmedRevenue (
    OUT p_total_revenue DECIMAL(12, 2)
)
BEGIN
    SELECT COALESCE(SUM(amount), 0.00)
    INTO p_total_revenue
    FROM Payment
    WHERE payment_status = 'PAID';
END //

-- Procedure 3 (INOUT): Update booking status and return the stored status
CREATE PROCEDURE UpdateBookingStatus (
    IN p_booking_id INT,
    INOUT p_status VARCHAR(20)
)
BEGIN
    UPDATE Booking
    SET booking_status = p_status
    WHERE booking_id = p_booking_id;

    SELECT booking_status
    INTO p_status
    FROM Booking
    WHERE booking_id = p_booking_id;
END //

DELIMITER ;

-- Execute Procedures
CALL GetPassengerBookings(1);

CALL GetConfirmedRevenue(@revenue);
SELECT @revenue AS confirmed_revenue;

SET @new_status = 'CONFIRMED';
CALL UpdateBookingStatus(4, @new_status);
SELECT @new_status AS returned_status;
```

---

## 7. Verification & Testing Checklist

* **Foreign Key & Constraint Checks:** Confirm invalid foreign keys, duplicate unique fields (`phone`, `email`, `pnr_number`, `class_code`), or invalid `CHECK` values are rejected.
* **Before-Insert Validation (`ValidateBookingAvailability`):** Test booking on a `CANCELLED` train, an unmapped class, or with `num_tickets > available_seats` and confirm error `45000` is raised.
* **After-Insert Automation (`AfterBookingCreated`):** Confirm inserting a valid booking reduces `available_seats` and inserts a `PENDING` row into `Payment`.
* **Payment-to-Booking Sync (`ConfirmBookingAfterPayment`):** Confirm updating a payment to `PAID` automatically changes the linked booking status to `CONFIRMED`.
* **Cancellation Seat Restoration (`RestoreSeatsOnCancellation`):** Confirm cancelling a booking restores `num_tickets` to `available_seats`.

---

## 8. Scope & Future Enhancements

* **Current Scope:** Designed as a structured **MySQL 8.x** database project focusing on relational schema design, constraints, views, stored procedures, and triggers.
* **Potential Enhancements:** Add intermediate station stop schedules and route distance tables, support seat/berth numbers and waitlist allocation, wrap multi-step booking workflows in explicit transactions with row-level locking (`FOR UPDATE`), or connect the database to a Python/FastAPI/Streamlit application.
