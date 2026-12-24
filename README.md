# EventHive Event Ticketing System

## Project Overview

EventHive is a PostgreSQL database project for managing events and ticket bookings. It stores users, events, and booking records, and answers practical questions such as which events have never been booked, which tech events have available seats, and how much revenue has been earned from confirmed bookings.

The project demonstrates relational database design using primary keys, foreign keys, and constraints, together with SQL joins, existence checks, filtering, grouping, and aggregate functions.

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- A user can make multiple bookings, and an event can have multiple bookings. The `bookings` table connects users and events.
- An organizer can create multiple events but cannot book an event they organize.
- User roles and booking statuses use `CHECK` constraints instead of ENUM types.
- A booking stores the ticket price total at the time of booking, so later ticket price changes do not affect historical revenue.
- Available seats must stay between zero and the total number of seats.
- Confirmed bookings reduce available seats, while cancellations restore them without deleting booking history.
- Passwords are stored as hashes using PostgreSQL's `pgcrypto` extension.
- Every table has `created_at` and `updated_at` timestamps. Automatically refreshing `updated_at` requires a database trigger.

## Database Tables

### Users Table

Stores the people who use the platform, including attendees and organizers.

Attributes:

- `id`: primary key, auto-generated.
- `name`: required.
- `email`: unique and required.
- `password`: required, stored as a hash.
- `role`: `attendee` or `organizer`, default `attendee`.
- `created_at`, `updated_at`: required timestamps.

### Events Table

Stores the events created by organizers.

Attributes:

- `id`: primary key, auto-generated.
- `title`: required and not unique because multiple events can share the same title.
- `description`: required.
- `category`: required.
- `event_date`: required timestamp with time zone.
- `location`: required.
- `total_seats`: greater than zero.
- `available_seats`: between zero and `total_seats`; initially equal to `total_seats`.
- `price`: zero or more, with two decimal places.
- `organizer_id`: foreign key referencing `users.id`.
- `created_at`, `updated_at`: required timestamps.

### Bookings Table

Stores ticket reservations and links users to events. Cancelled bookings remain in the table as booking history.

Attributes:

- `id`: primary key, auto-generated.
- `event_id`: foreign key referencing `events.id`.
- `attendee_id`: foreign key referencing `users.id`.
- `tickets_booked`: at least one.
- `total_price`: zero or more, calculated from the ticket quantity and the ticket price at booking time.
- `status`: `confirmed` or `cancelled`, default `confirmed`.
- `created_at`, `updated_at`: required timestamps.

## Table Relationships

| Relationship | Cardinality | Meaning |
| --- | --- | --- |
| Users to Events | 1:N | One organizer can create zero or more events. Each event belongs to one organizer. |
| Users to Bookings | 1:N | One user can make zero or more bookings. Each booking belongs to one user. |
| Events to Bookings | 1:N | One event can have zero or more bookings. Each booking belongs to one event. |
| Users to Events through Bookings | M:N | A user can book multiple events, and an event can be booked by multiple users. |

## ERD

![EventHive Entity Relationship Diagram](./erd.png)

The ERD shows the three tables, their attributes, data types, keys, constraints, and relationships. The many-to-many relationship between users and events is implemented through the `bookings` table.

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each query is labelled with a comment.

### Query 1: Booking History (INNER JOIN)

**Requirement:** Show every booking with the attendee's name and the event's title, including cancelled bookings. Sort by booking ID in ascending order.

**Explanation:** The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`. Both joins use `INNER JOIN` because each booking references a valid user and event. There is no status filter, so both confirmed and cancelled bookings appear.

### Query 2: Events with No Booking History (NOT EXISTS)

**Requirement:** Find events that have never had a booking, including cancelled booking history. Sort by event ID in ascending order.

**Explanation:** For each event, the subquery looks for any booking whose `event_id` matches that event. `NOT EXISTS` keeps only events for which no booking is found. An event with only cancelled bookings is not included because it still has booking history.

### Query 3: Available Tech Events (WHERE)

**Requirement:** Find tech events with available seats on or after `2027-02-01 09:00:00+06`. Sort by event date, then event ID, in ascending order.

**Explanation:** Three conditions are joined with `AND`: the category is `tech`, available seats are greater than zero, and the event date is on or after the specified cutoff. `TIMESTAMPTZ` makes the time-zone offset explicit.

### Query 4: Ticket Sales and Revenue (GROUP BY and HAVING)

**Requirement:** Show events with more than two confirmed booking records, including the number of confirmed bookings, total tickets sold, and revenue. Sort by revenue descending, then event ID ascending.

**Explanation:** `WHERE` filters out cancelled bookings before grouping. `GROUP BY` creates a separate group for each event, even when events share a title. `COUNT` counts confirmed booking records, while `SUM` calculates tickets sold and revenue. `HAVING` keeps only events with more than two confirmed bookings.

## Key Features

- Three related tables with primary and foreign keys.
- Unique, NOT NULL, CHECK, and default constraints.
- Historical booking totals stored independently of later ticket price changes.
- SQL queries using INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT, and SUM.
- PostgreSQL sample data for testing booking history, event availability, and revenue reports.

## Viva Video

Video link: 

## Conclusion

EventHive demonstrates how an event ticketing system can be modelled using three related PostgreSQL tables. The database design preserves booking history, supports ticket inventory management, and provides practical reports using relational SQL queries.
