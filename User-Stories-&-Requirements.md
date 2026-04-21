## User Story 1

As a restaurant worker, I want to see extracted reservation details from emails, so that I can quickly understand the request.

**Requirements:**

* System must extract reservation details (date, time, guests, name)
* System must display extracted data in the UI
* System must show the original email
* System must handle missing data (e.g. mark as “needs review”)

## User Story 2
As a restaurant worker, I want to send a confirmation reply, so that I can respond quickly.

** Requirements:**

* System must generate a confirmation email
* System must allow editing before sending
* System must send the email to the customer


## User Story 3

As a restaurant worker, I want to send a “no availability” reply, so that I can handle fully booked situations.

**Requirements:**

* System must generate a “no availability” reply
* System must allow editing
* System must send the reply via email

## User Story 4

As a restaurant worker, I want to review availability manually, so that I avoid incorrect bookings.

**Requirements:**

* System must not automatically confirm reservations
* System must require user action before sending a reply