# Extended Use Case

## Title: Ticket Booking
**Actor:** Passenger

### Scenario:
1. Passengers will select Date, Location, and Destination to check available flights.
2. Passengers will select a flight and book a ticket for that flight.

### Exception:
1. If all the seats on a particular flight are booked already, the passenger cannot book a ticket for that flight.

### Precondition:
1. Passengers can read English.
2. Passengers have devices that support internet service.
3. Passengers have internet connection.
4. Passengers are familiar with web browsing and can interact with website.

### Postcondition:
1. **Successful:** Passenger will get an Email/SMS with online ticket link.
2. **Unsuccessful:** Shows an error message and asks to try again.

## Title: Cancel a Booking
**Actor:** Passenger

### Scenario:
1. Passengers will check their current bookings.
2. Passengers can cancel any of their bookings.

### Exception:
1. Passengers will fail to cancel a booking if the remaining time for the flight is less than 72 hours.

### Precondition:
1. Passenger must cancel their booking 7 days before the flight to get a 100% refund.
2. Passengers must cancel their booking at least 72 hours before the flight for a 50% refund.

### Postcondition:
1. Passengers will be notified of the cancellation via Email/SMS.

## Title: Check Flights History
**Actor:** Passenger

### Scenario:
1. Passengers can check their flight history.

## Title: Check Current Bookings
**Actor:** Passenger

### Scenario:
1. Passengers can check their current bookings.

## Title: Get a Membership
**Actor:** Passenger

### Scenario:
1. Passengers can get a Membership for some extra facilities.

### Precondition:
1. Passengers must have at least 10 flight history.
2. Passengers must create an account.

### Postcondition:
1. Passengers will be notified of their membership with membership ID and online card via Email/SMS.
2. Passengers must renew their Membership every year.

## Title: Cancel Membership
**Actor:** Passenger

### Scenario:
1. Passengers can cancel their Membership.

### Precondition:
1. Passengers must have membership.
2. Passengers must have an account.

### Postcondition:
1. Passengers will be notified of the cancellation of their membership via Email/SMS.

## Title: Create Flight
**Actor:** Admin

### Scenario:
1. Admin can create flights and assign pilots and other staff.
2. Admin will set available seat numbers, Destination, Date and Time.
3. Admin will set the ticket price for the different type of seats.
4. Admin can make the flight available for the passengers.

### Precondition:
1. New flights must not overlap with another flight schedule.
2. Assigned pilots and other staff must be available in the new flight time.

### Postcondition:
1. All assigned staff and pilots will be notified via SMS or Email.

## Title: Edit Flight
**Actor:** Admin

### Scenario:
1. Admin can Edit a flight's Date, Time, and Transition time.

### Postcondition:
1. All assigned staff, pilots, and passengers who booked a ticket will be notified of the changes via SMS or Email.

## Title: Cancel Flight
**Actor:** Admin

### Scenario:
1. Admin can cancel a flight.

### Precondition:
1. Admin must give a valid reason for flight cancellation.

### Postcondition:
1. All assigned staff, pilots, and passengers who booked a ticket will be notified of the flight cancellation via SMS or Email.

## Title: Create Offer
**Actor:** Admin

### Scenario:
1. Admin can create offers for passengers who have a membership.

### Precondition:
1. Admin can create only one offer per flight.

### Postcondition:
1. Passengers with membership will be notified of the offer via SMS/Email.
