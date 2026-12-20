# Event-ticket-platform
Yosef's team project
## Team

| Name | Role |
|------|------|
| Yosef Askar| Event page UI |
| Yosef Mahmoud | Ticket page UI |
| Abdo| Door scanner UI |
| Youssef Marzok | Database |
| Youssef Wael | Database |



# TixGate - Event Ticket Platform

> **This is a college group project**, built collaboratively by our team as part of our university coursework.

TixGate is a desktop application for selling event tickets and checking people in at the door. It is built with **Python**, **Tkinter** (GUI) and **SQLite** (database), and its interface is designed to look like a small mobile app (360x620 window).

The app covers the full life of a ticket in three screens:

1. **Event page** - browse the event, pick your seats, and buy tickets.
2. **Your ticket** - view the ticket you just bought, copy its code, or "download" it.
3. **Door scanner** - validate a ticket code at the entrance and keep a live count of who is in.

---


# Event Ticket Platform (TixGate) 🎟️

> 🎓 **This is a college group project**, built collaboratively by our team as part of our university coursework.

A user-friendly, desktop-based Event Ticket Platform developed in Python. This project demonstrates a clean separation between the user interface and the data layer, using a Tkinter GUI and an SQLite database to manage events, seat booking, tickets, and door check-in.

## Key Features & Architecture 🛠️

* **Event Page & Seat Booking:**
   * Displays the event name, badge, ticket price, and the number of seats left out of the total.
   * Interactive seat map (4 seats per row) with a scrollbar, color-coded for available, selected, and booked seats.
   * Allows choosing 1 to 10 tickets and enforces selecting exactly that number of seats before buying.
   * Create new events with a custom name, price, and number of seats, or reset an event back to its default state.
* **Ticket Management:**
   * Generates a unique ticket code (e.g. `TIX-7F3K92`) after every successful booking.
   * "Your Ticket" screen shows the code, status (`Valid` / `Used` / `Cancelled`), booked seats, quantity, and total paid.
   * Copy the ticket code to the clipboard and send it directly to the scanner screen.
* **Door Scanner & Validation:**
   * Validates ticket codes at the entrance and rejects unknown, already used, or cancelled tickets.
   * Marks a ticket as `Used` after a successful scan, so it can never be used twice.
   * Live counters for people who entered (**In**) and remaining capacity (**Left**), where a ticket for 2 people adds 2 to the counter.
* **Database & Data Integrity (SQLite):**
   * Five related tables: `events`, `seats`, `tickets`, `ticket_seats`, and `door_stats`, with foreign keys and constraints enabled.
   * Bookings and scans run inside transactions (`BEGIN IMMEDIATE`) to prevent double-booking the same seat.
   * Automatically creates the database and fills it with demo data (Cairo Tech Night) on first launch, with a simple migration for older database versions.
* **Clean Code Organization:**
   * All database logic lives in a single file (`database.py`), while each screen is its own class (`EventPage`, `YourTicket`, `DoorScanner`) managed by a main app controller.

## Project Structure 📁

```
Event-ticket-platform/
│
├── Ticket platform/
│   ├── main.py
│   ├── first_interface.py
│   ├── Second_interface.py
│   ├── third_interface.py
│   ├── database.py
│   └── tixgate.db
│
└── README.md
```

## Demo Data 🧪

* **Event:** Cairo Tech Night (Early bird) - $12 per ticket - 200 seats
* **Seats available to book:** `A1`, `A2`, `A3`, `A4`, `B1`
* **Sample ticket:** `TIX-7F3K-92` (seats `B2, B3`, status `Valid`)

## How to Run 💻

1. Make sure Python 3.8+ is installed (Tkinter is included with the official Python installer).

2. Clone the repository:
```bash
git clone https://github.com/YosefMahmoud1207/Event-ticket-platform.git
```

3. Go into the project folder:
```bash
cd Event-ticket-platform/"Ticket platform"
```

4. Run the application:
```bash
python main.py
```

