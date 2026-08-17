# IPL Ticket Booking System (CS112 Project 32)

A comprehensive console-based IPL (Indian Premier League) match ticket booking management system implemented in **C**.

---

## 🏏 Overview

The **IPL Ticket Booking System** allows cricket fans to browse upcoming matches, choose teams and match venues, select seats via an interactive 2D seat matrix, order snacks, and complete payments through various simulated gateways. It also includes an administrative panel to manage match fixtures and view bookings.

---

## 🚀 Key Features

### 👤 Customer Portal
- **Match & Team Selection**: Browse matches by favorite teams, dates, and stadium venues.
- **Interactive Seat Matrix**: Real-time display of available and reserved seats.
- **Food & Snack Counter**: Add refreshments and snacks to the ticket order.
- **Multiple Payment Options**:
  - Net Banking
  - Credit Card
  - Debit Card
  - UPI Payment
- **Bill Generation**: Detailed invoice breakdown including ticket prices, snacks, taxes, and customer details.
- **Ticket Management**: Cancel booked tickets and view past order history.

### 🛡️ Admin Portal
- **Secure Admin Login**: Restrict match management access to authorized personnel.
- **Match Management**: Add new matches, schedules, and ticket pricing.
- **Fixture Control**: Delete or update existing fixtures.

---

## 🛠️ Tech Stack & Prerequisites

- **Language**: C (`C99` or later)
- **Compiler**: GCC / MinGW / Clang or MSVC

---

## 💻 How to Compile and Run

### Using GCC (MinGW on Windows)

```bash
# 1. Compile the source code
gcc main.c -o ipl_booking.exe

# 2. Run the application
./ipl_booking.exe
```

---

## 📁 Project Structure

```
├── main.c              # Main C source code for the IPL Booking System
├── .gitignore          # Git ignore file for binaries and temporary files
└── README.md           # Project documentation
```

---

## 📄 License
This project is developed for educational and academic purposes.
