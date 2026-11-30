Vehicle Rental Management System

A MySQL database project for managing a vehicle rental business. It stores vehicles, customers, rentals and payments, and shows basic SQL concepts such as joins, subqueries, views, stored procedures, triggers and transactions.

Tables
vehicles: vehicle name, type (Car, Bike, Van), daily rate and availability
customers: name, phone (unique), email and created date
rentals: customer, vehicle, rental, due and return dates, rental days, daily rate, total amount (calculated automatically) and status
payments: rental, amount, payment method, date and status

One customer can make many rentals, one vehicle can appear in many rentals, and one rental can have many payments.

Features
Create, insert, update and delete records
Filtering, sorting and aggregate queries (COUNT, AVG, SUM)
INNER, LEFT and RIGHT joins
Subqueries
Views: vehicle_details, rental_details, active_rentals
Stored procedures: get_available_vehicles, add_customer, customer_rental_history
Triggers that update vehicle availability when a rental is added or returned
Transactions with COMMIT, SAVEPOINT and ROLLBACK


Author

Lebaku Yaswanth Reddy
