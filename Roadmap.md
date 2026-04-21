Step 1 – Define Problem & Scope

* Identify manual reservation workflow
* Define MVP (email → extract → suggest reply)

⸻

Step 2 – Setup Backend

* Create FastAPI app
* Add basic endpoints
* Setup project structure

⸻

Step 3 – Email Retrieval

* Connect to mailbox (IMAP)
* Fetch unread emails
* Store raw emails

⸻

Step 4 – AI Processing

* Extract: date, time, guests, name, phone
* Generate 2 replies:
    * Confirm
    * Alternative

⸻

Step 5 – Database

* Store reservations
* Store email status (new / processed)

⸻

Step 6 – Web UI

* Show incoming requests
* Display extracted data
* Add buttons:
    * Confirm
    * Alternative

⸻

Step 7 – Send Replies

* Send email via SMTP
* Mark request as processed

⸻

Step 8 – Local App Setup

* Create launcher
* Run system locally
* Open UI automatically

⸻

Step 9 – Testing

* Test with real emails
* Handle missing/unclear data

⸻

Step 10 – Improvements (Optional)

* Conflict highlighting
* Reservation list by date
* Better UI