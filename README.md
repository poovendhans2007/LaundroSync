# Hostel Laundry Booking System — LocalStorage Edition

A frontend-only prototype. No backend, Node.js, Express, MongoDB, SQL database, or server is required.

## Run locally
1. Extract this ZIP.
2. Open `index.html` in Chrome, or open the folder in VS Code and use Live Server.
3. Sign in using one of the demo accounts below.

## Demo accounts
- Student: `STU1001` / `student123`
- Laundry worker: `worker` / `worker123`
- Admin: `admin` / `admin123`

Students can also create new student accounts. Worker/admin roles are preconfigured demo accounts.

## Features
- Student sign-in and registration
- Four machine booking grid, 07:00–21:00
- 45-minute wash slot concept
- Maximum two active bookings per student
- Cancel a booked slot
- Student booking history
- Worker schedule dashboard
- Worker can update status: Booked, In progress, Completed, No show
- Shared booking data between student and worker sessions in the same browser profile

## LocalStorage limitation
All users and bookings are stored in the browser's LocalStorage. Data is local to that browser profile and device. A student using one device cannot automatically share bookings with a worker using another device. Clearing browser site data may erase this prototype's records. This is suitable for a demo on one shared browser/device, not a multi-device production hostel system.

## GitHub Pages
Upload `index.html`, `style.css`, `app.js`, and `README.md` to a GitHub repository. In Settings → Pages, choose Deploy from a branch, `main`, and `/ (root)`. No Render or backend hosting is needed.
