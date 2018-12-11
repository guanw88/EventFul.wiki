# Database Schema
Needs to be able to handle: 
Events, Registration / Tickets, Categories, Bookmark Events

## Users 
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| :-------:|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique|
| email | string      | not null, indexed, unique |
| first_name | string | not null|
| last_name | string | not null|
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
| category_id | integer | not null, foreign key on category.id|
| organizer_id | integer | not null, foreign key on user.id|
| start_datetime | datetime | not null|
| end_datetime | datetime | not null|
| address | string | not null|
| city | string | not null|
| state | string | not null, custom validation for only valid states|
| zip | string | not null, custom validation for only valid zips |
| description | text | not null|
| image_url | string | optional |
| private_event_yn | boolean | not null, inclusion: true, false |

## Tickets
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
| event_id | integer | not null, indexed |
| ticket_type | string | not null|
| order_no | integer | not null, indexed, unique |
| purchase_date | date | not null|
| purchase_price | money | not null|
| confirmation_code | string | not null, indexed, unique|

## Purchases (Joins Table to Track User Purchases)
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
| user_id | integer | not null, indexed |
| ticket_id | integer | not null, indexed |

## EventAvailability (Joins Table to Track Ticket Availability)
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
| event_id | integer | not null, indexed|
| ticket_id | integer | not null, indexed|

## Categories
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
|category_name | string | not null|

## EventCategories (Joins Table to Track Ticket Categories)
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
| event_id | integer | not null, indexed|
| category_id | integer | not null, indexed|

## Bookmarks (Joins Table to Track Bookmarked Events)
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
|id | integer | not null, primary key|
| user_id | integer | not null, indexed|
| event_id | integer | not null, indexed|
