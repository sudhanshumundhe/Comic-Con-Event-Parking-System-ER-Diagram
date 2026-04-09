# Comic-Con Event Parking System – ER Diagram (Assignment)

## Live ER Diagram

You can view the complete ER diagram using the link below:

https://app.eraser.io/workspace/ulnYvb7yGOJ0q3xz8fQO?origin=share&diagram=usbnB7oRbabWaLzBM-CLT

---

## Assignment Overview

This assignment focuses on designing an **Entity Relationship (ER) Diagram** for a multi-zone parking management system used during a large event such as Comic-Con India.

During the event, thousands of visitors arrive using different vehicle types such as bikes, cars, SUVs, cabs and EV vehicles. The venue contains multiple parking zones and levels, with some areas reserved for VIP guests, staff members, exhibitors, creators, cosplayers and EV charging vehicles.

The objective of this assignment is to design a structured database model that can track vehicle entry, parking spot allocation, parking sessions, ticket generation and payment records.

---

## Entities Included

The ER diagram includes the following entities:

* Users
* User Categories
* Vehicles
* Vehicle Categories
* Parking Zones
* Parking Spots
* Parking Spot Categories
* Parking Sessions
* Parking Tickets
* Payments

---

## Key Concepts Modeled

The ER diagram is designed to support the following:

* Tracking vehicles entering the parking facility
* Managing different vehicle categories
* Allocating parking spots based on availability
* Handling reserved parking areas for VIP, staff, exhibitors and EV charging
* Recording entry and exit timestamps
* Generating parking tickets
* Tracking parking sessions
* Recording payment details
* Managing spot availability across parking zones and levels

---

## Relationships

The system models relationships such as:

* One user can have multiple vehicles
* One vehicle can create multiple parking sessions
* One parking zone can contain multiple parking spots
* One parking spot can be reused across multiple parking sessions
* Each parking session generates a parking ticket
* Each parking ticket can have a payment record

---

## Tools Used

* ER Diagram Tool: **Eraser**

---

## Submission

This repository contains the ER diagram created for the **Comic-Con Event Parking System database design assignment**.
