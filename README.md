# Hotel Management System

A console application for running a small hotel: rooms, guests, bookings, payments, invoices, housekeeping and reports. The interface is in Polish.

**Stack:** Python, SQLAlchemy, SQLite, pandas, Matplotlib, ReportLab

## Features

- Rooms: add, edit, search, sort and change status
- Bookings: create, cancel, check in and check out, with availability checks and discounts
- Payments and invoices, exported to TXT or PDF
- Reports: occupancy, revenue, cancellations, arrivals and departures (TXT and CSV export)
- Housekeeping tasks linked to room status
- Three user roles (administrator, receptionist, housekeeper); passwords are stored as salted scrypt hashes

## Run it

```bash
git clone https://github.com/Styneek/PythonHotelManagement.git
cd PythonHotelManagement
pip install -r requirements.txt
python -m src.database.migrate   # optional: load sample data
python main.py
```

The database is created on the first run, with one account: `admin` / `adminpass`. This is a demo password. To set your own, define `HOTEL_ADMIN_PASSWORD` before the first run.

## Structure

- `main.py`: menus and user input
- `src/services/`: business logic (bookings, payments, reports and so on)
- `src/database/`: SQLAlchemy models, queries and sample data import
- `src/models/`: domain classes
