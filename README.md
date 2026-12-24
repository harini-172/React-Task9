# React-Task9
App.jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [booking, setBooking] = useState(null);

  const bookFlight = () => {
    // Prompt dialog
    const name = prompt("Enter your name:");

    if (name === null || name.trim() === "") {
      alert("Please enter your name!");
      return;
    }

    const destination = prompt(
      "Enter your destination:\n1. Chennai\n2. Delhi\n3. Mumbai\n4. Bangalore"
    );

    if (destination === null || destination.trim() === "") {
      alert("Please enter a destination!");
      return;
    }

    // Confirm dialog
    const confirmBooking = confirm(
      `Hello ${name}!\nDo you want to book a flight to ${destination}?`
    );

    if (confirmBooking) {
      const newBooking = {
        name: name,
        destination: destination
      };

      setBooking(newBooking);

      // Alert dialog
      alert("Flight booked successfully!");
    } else {
      alert("Booking cancelled!");
    }
  };

  return (
    <div className="container">
      <div className="booking-card">
        <h1>✈ Flight Ticket Booking</h1>
        <p className="subtitle">
          Book your flight easily and comfortably.
        </p>

        <div className="flight-icon">✈️</div>

        <h2>Ready to Fly?</h2>
        <p>Click below to start your flight booking.</p>

        <button onClick={bookFlight}>
          Book Your Flight
        </button>

        {booking && (
          <div className="result">
            <h3>Booking Details</h3>
            <p><strong>Passenger:</strong> {booking.name}</p>
            <p><strong>Destination:</strong> {booking.destination}</p>
            <p className="success">Booking Confirmed!</p>
          </div>
        )}
      </div>
    </div>
  );
}

export default App;
App.css

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #dbeafe, #e9d5ff);
}

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.booking-card {
  width: 100%;
  max-width: 450px;
  background: white;
  padding: 35px;
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.12);
}

h1 {
  color: #4338ca;
  font-size: 27px;
  margin-bottom: 12px;
}

.subtitle {
  color: #666;
  margin-bottom: 25px;
}

.flight-icon {
  font-size: 65px;
  margin: 20px 0;
}

h2 {
  color: #222;
  margin-bottom: 10px;
}

.booking-card p {
  color: #666;
}

button {
  background: #4f46e5;
  color: white;
  border: none;
  padding: 14px 28px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  margin-top: 25px;
  transition: 0.3s;
}

button:hover {
  background: #3730a3;
  transform: translateY(-2px);
}

.result {
  margin-top: 25px;
  padding: 18px;
  background: #f0fdf4;
  border: 1px solid #86efac;
  border-radius: 10px;
  text-align: left;
}

.result h3 {
  color: #166534;
  text-align: center;
  margin-bottom: 12px;
}

.result p {
  margin: 8px 0;
  color: #333;
}

.result .success {
  color: #15803d;
  font-weight: bold;
  text-align: center;
  margin-top: 15px;
}

@media (max-width: 480px) {
  .booking-card {
    padding: 25px 18px;
  }

  h1 {
    font-size: 23px;
  }
}
