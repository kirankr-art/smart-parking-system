# smart-parking-system
# Smart Parking System

A responsive Smart Parking System web application built with **HTML, CSS, JavaScript, Python (Flask), and SQLite**.

## Features
- **Login & Registration** with field validation, Show/Hide Password, Remember Me, Forgot Password, and Email Verification
- **Live Dashboard** showing total slots (20), Available (Green), Occupied (Red), Reserved (Yellow), occupancy percentage, and live clock
- **Book & Release Slots**: Click a green slot to book (turns red) and click an occupied slot to release (turns green) with duration calculation
- **Search & History**: Search by Vehicle Number, Owner Name, or Slot Number and view complete booking history
- **QR Code & PDF Receipt**: Generate a QR pass and download a PDF receipt for any booking
- **Admin Panel** (`/admin/login`): Add/remove slots, view/delete bookings, manage users, and reset all parking
- **Light / Dark Mode**, responsive design, and toast notifications

## Tech Stack
- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Python (Flask)
- **Database**: SQLite (`smart_parking.db`)
- **Extras**: `qrcode`, `Pillow`, `reportlab`, `pytest`

## Setup & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/smart-parking-system.git
   cd smart-parking-system
   ```

2. **Install dependencies**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Start the app**
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000` in your browser.

## Demo Credentials
- **User**: `Aarav Sharma` | `demo@smartparking.com` | `9876543210` | `User@123`
- **Admin** (*Admin Login* tab): `admin@smartparking.com` | `Admin@123`

## Run Tests
```bash
pytest -v
```
