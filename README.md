# ✈️ Airline Flights Booking Analysis Dashboard

This project presents a comprehensive Power BI dashboard that analyzes airline flight bookings across major Indian cities. It provides insights into ticket pricing trends, flight patterns, and customer booking behaviors. The dashboard is designed to assist airline operators, data analysts, and decision-makers in understanding key business drivers in the air travel industry.

---

## 📊 Dashboard Overview

The dashboard offers visual analysis of:

- **Flight distribution by time** – Departure and arrival times (morning, evening, etc.)
- **Flight volumes** – By source and destination cities
- **Ticket pricing trends** – Analyzed by:
  - Airline
  - Class (Business vs Economy)
  - Route
  - Time of booking (days left before departure)
  - Departure and arrival time
- **Top routes** – With highest and lowest average ticket prices
- **Booking behavior** – Including the impact of booking time on price

---

## 📁 Dataset Description

The dataset consists of 300,000+ flight booking records with the following key fields:

| Column            | Description                             |
|-------------------|-----------------------------------------|
| `airline`         | Name of the airline (e.g., Vistara, Indigo) |
| `flight`          | Flight number                            |
| `source_city`     | City of departure                        |
| `destination_city`| Arrival city                             |
| `departure_time`  | Time of departure (Morning, Night, etc.) |
| `arrival_time`    | Time of arrival                          |
| `stops`           | Number of stops (e.g., non-stop, one-stop)|
| `class`           | Ticket class (Economy / Business)        |
| `duration`        | Flight duration in hours                 |
| `days_left`       | Days left until departure when booked    |
| `price`           | Final ticket price                       |
| `route`           | Route in the format: City A → City B     |

> **Note**: Data is anonymized and used solely for analytical and educational purposes.

---

## 🧰 Tools & Technologies

- **Power BI** – Data visualization and interactive dashboard design
- **Power Query** – For data transformation and cleaning
- **Microsoft Excel** – Initial data inspection and formatting

---

## 💡 Key Insights

- **Vistara** offers the highest average ticket price (~30K), followed by Air India (~24K).
- **Indigo** has the lowest average fare (~5K), making it a budget-friendly option.
- **Business class** fares average around 53K, significantly higher than economy (7K).
- Booking flights **closer to the departure date** significantly increases the price.
- Most flights depart in the **morning** and arrive at **night**.
- **Delhi** and **Mumbai** are the busiest cities for flight departures and arrivals.

---

## 📸 Dashboard Preview

<img width="1437" height="814" alt="Screenshot 2025-08-07 233934" src="https://github.com/user-attachments/assets/650be706-1b45-4124-bd0c-5af994079c07" />

---

## 🏁 Getting Started

To explore the dashboard:

1. Clone this repository or download the `.pbix` file.
2. Open the file using **Power BI Desktop**.
3. Interact with filters and visuals to explore insights.
4. Optionally, replace the dataset with live or updated data.

---

## 📌 Repository Structure

