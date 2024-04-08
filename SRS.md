# Software Requirements Specification <br/>for <br/>Airplane Ticket Management System
**Prepared by** <br/>
Mubasshir Sadat - 2212468642 <br/>
Mazharul Islam Khan - 2212389042 <br/>
Minhazur Rahman - 2211255042 <br/>
Md. Tohedul Anwar Rakib - 2211812042 <br/>
<br/>
**North South University <br/>**
**Software Engineering (CSE - 327) <br/>**
**8 April 2024**
# Revision History
| Revision  |    Date    |        Author       | Description |
| --------- | ---------- | ------------------- | ----------- |
|    1.0    | 07.04.2024 |   Minhazur Rahman   |             |
|    2.0    | 07.04.2024 | Md Mazharul Islam Khan |             |
# Introduction
## Purpose
The Airplane Ticket Management System aims to provide an efficient platform for managing airline ticket bookings, reservations, cancellations, and passenger information. This system caters to both passengers and airline staff, streamlining the ticketing process and enhancing the overall travel experience.

## Intended Audience
- Developers
- Project Testers
- Airline Staff (Ticketing Agents, Administrators)
- Passengers

## Intended Use
### Developers:
Developers can use this SRS to easily understand what the project is about, which part they should focus more on, which part to improve, find if there is any scope to add new features or function for any upgrade.
### Project Testers:
Testers can use this SRS to test the software as per requirements. This will make the testing more organized as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.
### Marketing Department:
Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how these features will help the clients or users.
### Passenger:
Passengers can use the system to book, modify, or cancel airline tickets, as well as view flight schedules and availability.
### Airline Staff:
Airline staff can use this system to efficiently manage ticket bookings, reservations, and passenger information.

## Product Scope
The Airplane Ticket Management System is a comprehensive web-based application designed to facilitate airline passengers and staff in managing various aspects of air travel. It aims to address the following needs and provide essential services to enhance the overall experience of travelers and streamline airline operations.

Benefits of the Airplane Ticket Management System:

1. User-friendly interface for booking flights, modifying reservations, and managing passenger information.
2. Convenient access to flight schedules, availability, and pricing information.
3. Seamless booking process for both individual and group travel arrangements.
4. Efficient management of ticket reservations and cancellations.
5. Real-time updates on flight status, delays, and cancellations.
6. Integration with payment gateways for secure and hassle-free transactions.
7. Access to comprehensive reports and analytics for airline staff to optimize operations and improve customer service.
8. Enhanced communication channels for passengers to interact with airline representatives and resolve queries.

Objective of the Airplane Ticket Management System:

1. To provide a centralized platform for managing all aspects of airline ticketing and passenger services.
2. To streamline the booking process and improve the efficiency of ticket reservations, modifications, and cancellations.
3. To enhance the overall travel experience for passengers by providing timely information and convenient services.

Goals:

1. Ensure seamless and hassle-free booking experience for passengers, minimizing the risk of errors and delays.
2. Enhance operational efficiency for airline staff by automating ticketing processes and providing comprehensive tools for managing flight schedules and passenger information.
3. Improve customer satisfaction by offering personalized services, timely updates, and responsive support channels.

The Airplane Ticket Management System aims to revolutionize the way airline tickets are booked, managed, and serviced, ultimately contributing to a more efficient and enjoyable travel experience for passengers and airline staff alike.

## Risk Definition
- Server downtime or network issues may affect system availability.
- Security breaches could lead to unauthorized access to passenger information.
- System bugs or errors may disrupt ticketing operations.

# Overall Description
The Airplane Ticket Management System aims to provide a comprehensive platform for managing airline ticket bookings, reservations, and passenger information. This web-based application will serve as a centralized hub for both passengers and airline staff, facilitating seamless ticketing operations and enhancing the overall travel experience.

## User Classes and Characteristics
The Airplane Ticket Management System caters to various user classes with specific characteristics:

- *Passengers:* Individuals who book, modify, or cancel airline tickets for their travel needs.
- *Airline Staff:* Ticketing agents and administrators responsible for managing flight schedules, ticket bookings, and passenger information.

## User Needs
The system addresses the following user needs:

- *Passengers:* Users require a convenient platform to search for flights, book tickets, and manage their reservations efficiently. They also seek access to up-to-date flight information and seamless booking processes.
- *Airline Staff:* Staff members need tools to manage ticketing operations effectively, including flight scheduling, reservation management, and passenger assistance.

## Operating Environment
The Airplane Ticket Management System operates within the following environment:

- *Operating System:* The system supports various operating systems with web browsing capabilities.
- *Database:* MySQL is used for database management.
- *Platform:* The system is developed using HTML, CSS, and PHP.

## Constraints
The development of the Airplane Ticket Management System is subject to the following constraints:

- The application must be developed using PHP language.
- The system must be compatible with the client's operating environment, primarily Windows.
- The project must be completed within a specified timeframe of 2 months.

## Assumptions
The system operates under the following assumptions:

- Users possess basic English language skills for interacting with the system.
- Users have internet-enabled devices capable of accessing the application.
- Users have access to an internet connection for utilizing the system's services.
- Users are familiar with web browsing and can navigate through the website effectively.

# Requirements
## Functional Requirements

**As a Passenger** <br/>
**I want to** search for flights based on departure and destination airports, date, and time <br/>
**so that**, I can find suitable options for my travel plans.

**Confirmation:**
- Upon entering the required details such as departure and destination airports, date, and time, the system should display a list of available flights.
- The displayed flights should include relevant details such as airline name, departure and arrival times, and ticket prices.
- The search results should be accurate and relevant to the specified criteria.

**As a Passenger** <br/>
**I want to** view available flights and their details, including price and seating options <br/>
**so that**, I can make an informed decision before booking.

**Confirmation:**
- The system should present a comprehensive list of available flights based on the search criteria provided by the passenger.
- Each flight listing should include detailed information such as ticket prices, seating options (e.g., economy, business class), and any additional amenities offered.
- Passengers should be able to compare and evaluate different flight options easily within the system.

**As a Passenger** <br/>
**I want to** book a flight by providing passenger details and payment information <br/>
**so that**, I can confirm my travel arrangements.

**Confirmation:**
- The system should guide passengers through the booking process, prompting them to enter required information such as personal details and payment details.
- Upon successful submission of booking details, passengers should receive confirmation of their booking along with relevant ticket information.
- Passengers should be able to complete the booking process smoothly without encountering any technical errors or disruptions.

**As a Passenger** <br/>
**I want to** view my booking history and have the option to print or email my tickets <br/>
**so that**, I can easily access and manage my travel itinerary.

**Confirmation:**
- The system should provide a user-friendly interface for passengers to access their booking history, displaying details such as past and upcoming flights, dates of travel, and booking status.
- Passengers should have the option to print their tickets directly from the system or receive them via email for convenient access.
- The booking history should be accurate and up-to-date, reflecting any changes or cancellations made to previous reservations.

**As a Passenger** <br/>
**I want to** receive notifications regarding flight status updates, such as delays or cancellations <br/>
**so that**, can adjust my travel plans accordingly.

**Confirmation:**
- The system should have automated mechanisms in place to send real-time notifications to passengers in the event of flight delays, cancellations, or other changes to their travel itinerary.
- Notifications should be delivered via email, SMS, or within the system's user interface, ensuring that passengers are promptly informed of any disruptions to their flights.
- Passengers should have the option to receive notifications in their preferred format and update their contact preferences as needed.

**As a Passenger** <br/>
**I want to** be able to cancel my flight reservation if my travel plans change.

**Confirmation:**
- The system should provide a feature for passengers to cancel their flight reservations easily and efficiently.
- Passengers should be able to access their booking history and select the reservation they wish to cancel.
- Upon selecting the reservation for cancellation, passengers should be prompted to confirm their decision.
- After confirmation, the system should process the cancellation request and update the booking status accordingly.
- Passengers should receive a confirmation notification indicating that their reservation has been successfully canceled.
- Any applicable refund or cancellation fees should be processed automatically, and passengers should be informed of any associated charges.

**As a Passenger** <br/>
**I want to** check offers or discounts available for flights <br/>
**so that**, I can take advantage of any available deals.

**Confirmation:**
- The system should provide a section for passengers to view any available offers or discounts for flights.
- Passengers should be able to easily access information about offers or discounts directly within the booking process.
- Any applicable offers or discounts should be clearly displayed, along with any terms and conditions associated with them.

**As a Passenger** <br/>
**I want to** receive a membership card after traveling 3 times <br/>
**so that**, I can benefit from exclusive perks such as discounts.

**Confirmation:**
- The system should track the number of times a passenger has traveled.
- Once a passenger has traveled 3 times, they should automatically receive a membership card.
- The membership card should entitle the passenger to a 10% discount on future flights.

**As a Passenger** <br/>
**I want to** have the option to redeem my membership card for a 10% discount on flights <br/>
**so that**, I can save money on my travel expenses.

**Confirmation:**
- Passengers with a membership card should have the option to redeem it for a 10% discount when booking flights.
- The discount should be applied automatically during the booking process for eligible passengers.
- Passengers should be notified of the discount and the amount saved upon successful redemption.

**As an Airline Staff** <br/>
**I want to** manage flight schedules by adding, updating, or canceling flights <br/>
**in order to** effectively organize flight operations.

**Confirmation:**
- The system should provide options for adding new flights, updating existing flight schedules, and canceling flights if necessary.
- Upon adding or updating a flight schedule, the changes should be reflected accurately in the system's database.
- The cancellation of flights should be processed smoothly without causing any disruptions to existing bookings or operations.

**As an Airline Staff** <br/>
**I want to** view passenger bookings, including details such as name, seat assignment, and payment status <br/>
**in order to** efficiently manage flight reservations.

**Confirmation:**
- The system should provide access to a centralized database containing passenger bookings for all flights.
- Each passenger booking entry should include relevant details such as passenger name, assigned seat number, and payment status (e.g., paid, pending).
- Airline staff should be able to retrieve and view passenger booking information quickly and accurately.

**As an Airline Staff** <br/>
**I want to** process ticket reservations, modifications, and cancellations on behalf of passengers <br/>
**in order to** ensure smooth and efficient ticketing operations.

**Confirmation:**
- The system should provide an interface for airline staff to manage ticket reservations, including the ability to create new bookings, modify existing bookings, and cancel bookings as needed.
- Staff members should be able to update passenger details, change flight itineraries, and process refunds or cancellations seamlessly within the system.
- Any changes made by airline staff should be reflected accurately in the system's database and communicated to passengers promptly.

**As an Airline Staff** <br/>
**I want to** generate reports on ticket sales, flight occupancy, and revenue <br/>
**in order to** analyze key performance metrics and make informed business decisions.

**Confirmation:**
- The system should offer functionality for generating customizable reports on ticket sales, providing insights into trends and patterns in ticket purchases over time.
- Reports on flight occupancy should display data on seat availability, occupancy rates, and any fluctuations in demand for specific flights.
- Revenue reports should include details on total ticket sales, revenue generated per flight, and comparisons with previous periods to track financial performance.
- The generated reports should be accurate, comprehensive, and accessible to authorized airline staff for analysis and decision-making purposes.

**As an Airline Staff** <br/>
**I want to** manage passenger inquiries and requests effectively, providing timely assistance and support <br/>
**in order to** ensure a positive customer experience.

**Confirmation:**
- The system should feature a dedicated interface for handling passenger inquiries and requests, allowing airline staff to respond promptly and professionally to customer queries.
- Staff members should be able to access passenger information quickly and efficiently, facilitating seamless communication and resolution of issues.
- The system should track the status of each inquiry or request, ensuring that all customer interactions are addressed in a timely manner and followed up as needed.

## Non-Functional Requirements

### Performance Requirements
#### Concurrent User Requests Handling
The system must be capable of handling concurrent user requests efficiently, without significant delays. This ensures that users can interact with the system smoothly, even during peak usage periods.

#### Response Time
Response times for user interactions should be within acceptable limits to provide a seamless user experience. This includes actions such as searching for flights, booking tickets, and modifying reservations.

### Security Requirements
#### Data Encryption
User data must be encrypted both during transmission over the network and storage within the system's databases. This protects sensitive information from unauthorized access or interception by malicious parties.

#### Role-Based Access Control
Access to sensitive information should be restricted based on user roles. This ensures that only authorized personnel, such as airline staff, have access to confidential data such as passenger details and payment information.

### Error Handling
#### Graceful Error Handling
The system should handle errors gracefully, providing informative error messages to users when issues occur. This helps users understand the nature of the problem and how to resolve it, reducing frustration and confusion.

#### Error Logging
Error logs should be generated automatically by the system whenever errors occur. These logs provide valuable information for system administrators to troubleshoot issues and identify underlying problems that need to be addressed.

### Safety Requirements
#### Data Protection Compliance
The system must comply with data protection regulations to ensure passenger privacy and prevent unauthorized access to sensitive information. This includes adhering to standards such as GDPR (General Data Protection Regulation) to safeguard user data.

#### Backup and Recovery Mechanisms
Backup and recovery mechanisms should be implemented to prevent data loss in case of system failures or disasters. Regular backups of system data should be performed and stored securely, allowing for quick restoration of services in the event of an emergency.

# Appendices
## Glossary
- SRS: Software Requirements Specification
- MySQL: An open-source relational database management system