# React implementation — Ticket App

## Stack
- React 18 (Vite)
- React Router v6
- Tailwind CSS (optional)
- LocalStorage-based auth (key: `ticketapp_session`)

## Setup
1. cd react
2. npm install
3. npm run dev

## Test user
- Email: tester@example.com
- Password: Password123!

## Notes
- Protected routes use getSession() which reads `ticketapp_session`.
- Tickets are persisted in localStorage under the key `ticketapp_tickets`.
- Accessibility notes: semantic HTML, focus states applied.

