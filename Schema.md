# Database Schema
Needs to be able to handle: 
Events, Registration / Tickets, Categories, Bookmark Events

## Users 
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique|
| email | string      | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Events 
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id | integer | not null, primary key|
| date | date | not null, indexed|
| event_name | string | not null |
| organizer_id | integer | not null, foreign key on user.id|
| start_datetime | datetime | not null|
| end_datetime | datetime | not null|
| location | string | not null|
| gps_location | point | |
| description | text | not null|
| image_url | string | |
| private_event_yn | boolean | not null|

## TicketAvailability
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id | integer | not null, primary key|
|event_id| integer | not null, indexed|
|ticket_type | string | not null|
|num_available| integer | not null|
|num_purchased | integer | not null|
|price | money | not null|

## Ticket
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
| purchaser_id | integer | not null, indexed |
| event_id | integer | not null, indexed |
| order_no | integer | not null, indexed, unique |
| purchase_date | date | not null|
| purchase_price | money | not null|
| confirmation_code | string | not null, indexed, unique|