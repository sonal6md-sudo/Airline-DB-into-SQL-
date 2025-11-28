# ✈️ Airline Database Project (SQL)

This project explores a real-world Airline Database using SQL.  
It includes several connected tables such as bookings, tickets, flights, airports, aircrafts, seats, and boarding passes.

---

## 📁 Project Overview

The database simulates an airline reservation system.  
Based on the AirlineDB documentation (SkilloVilla):

- A booking can include multiple passengers  
- Each ticket is unique and may include multiple flight segments  
- Flights go from one airport to another and repeat on different dates  
- Boarding passes ensure unique seat assignments  
- Aircraft models define available seats  
- All tables are linked through keys to form a complete airline system  

---

## 🛠️ Technologies Used
- SQL  
- Joins & Subqueries  
- Group By, Having, Filtering  
- Relational Database Concepts  
- ER Diagram Analysis  

---

## 🧩 Database Structure (Summary)

Main tables include:
- **Bookings**
- **Tickets**
- **Ticket_flights**
- **Flights**
- **Airports_data**
- **Aircrafts_data**
- **Seats**
- **Boarding_passes**

These tables connect to show the full flight flow from booking → ticket → flight → seat.

---

## 📝 Sample SQL Queries

### 1️⃣ List flights with departure & arrival cities
```sql
SELECT f.flight_id, a1.city AS departure_city, a2.city AS arrival_city
FROM flights f
JOIN airports_data a1 ON f.departure_airport = a1.airport_code
JOIN airports_data a2 ON f.arrival_airport = a2.airport_code;
