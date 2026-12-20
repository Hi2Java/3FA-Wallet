# FortiWallet | 3FA-Wallet

FortiWallet is a web-based digital wallet prototype developed as a Final Year Project.
It demonstrates password sign-in, a one-time code for login, and a separate
six-digit PIN for transfers. Passwords and PINs are both knowledge factors.
This demo does not establish three independent authentication factors.

## Features

- Register a wallet with a starting balance of RM 0.00.
- View the balance, incoming transfers and interactive cash flow chart.
- Save recipients with nicknames and transfer simulated funds.
- Link a test card or enter a test card for a simulated top-up.
- Filter transaction history and manage passwords and PINs.

## Technology

HTML, CSS, JavaScript, SVG, Node.js, Express, express-session, bcrypt,
MySQL and mysql2. The project includes Nodemailer, with email delivery
disabled in this public demo.

## Local setup

1. Install Node.js with npm and MySQL. Run npm ci in the project folder.
2. On a fresh local MySQL instance, run schema.sql to create fyp_database and its tables.
3. Copy .env.example to .env. Set DB_USER and DB_PASSWORD for your local MySQL account.
   Set SESSION_SECRET to a unique random value. Generate one with the command below.
4. Run npm start and open http://127.0.0.1:3000 in your browser.
5. Register two test accounts. Read login and top-up codes in the server terminal.
   Add simulated funds to one wallet, then transfer to the other using the sender's PIN.

Generate a session secret locally:

    node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"

## Demo limitations

Use fictional test data only. Never enter real card numbers, personal passwords
or banking credentials. No real bank or payment gateway is connected.
Login, password reset and top-up codes appear in the server terminal.
Anyone with terminal access can read them. Keep the demo local and never
publish .env files, terminal logs or database exports.

## Screenshots

### Login Page
![Login Page](photos/login.png)

### OTP Verification
![OTP Verification](photos/otp-verification.png)

### Dashboard
![Dashboard](photos/dashboard.png)

### Transfer Page
![Transfer Page](photos/transfer.png)

### Transaction History
![Transaction History](photos/transaction-history.png)
