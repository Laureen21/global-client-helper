# global-client-helper
# Global Client Helper

Documented API requests that help a remote virtual or executive assistant
prepare for meetings, invoices and travel with international clients.

Built by Laureen Mwende Muthiani as Quest 1 of the
Nexlevr AI Integration internship, Beginner track.

## The problem
Assistants working with international clients can book a meeting on the
client's public holiday, quote an invoice at the wrong exchange rate,
or forget the client's time zone.

## What's inside
| Folder | What it answers | Data source |
|---|---|---|
| 1. Money Desk | What is an invoice worth in KES today, or on a past date? | ExchangeRate-API, Frankfurter, Fawaz Ahmed's currency API |
| 2. Holiday Desk | Is the client's country on a public holiday? | Nager.Date |
| 3. Time and Weather Desk | What time and weather is it for the client? | Open-Meteo |
| 4. Task Desk | Practice requests for creating, updating and deleting data (POST, PUT, DELETE) | JSONPlaceholder |

## Live documentation
https://www.postman.com/laureenmuthiani-284247/global-client-helper

## How to use it
1. Download `Global-Client-Helper.postman_collection.json` from this repo.
2. In Postman, click Import and choose the file.
3. Open any request, click Send, and read the response.

No account or API key is needed for the data sources.

## What I learned
- How to send GET, POST, PUT and DELETE requests
- How to read responses and status codes
- How to document requests clearly and publish them
- How to use environments and a mock server

## Screenshots
![Documentation page](Screenshot%202026-12-19%20201022.png)
![Request with 200 OK](Screenshot%202026-12-20%20095431.png)
![Folder list](Screenshot%202026-12-20%20095916.png)
