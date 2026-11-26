# ATM Machine

A full ATM Machine web app — card + PIN login, balance, withdraw, deposit, fast cash, transfer, mini statement and PIN change. A web development project.

- **Login:** 16-digit card number + 4-digit PIN on an on-screen keypad
- **New account:** name + PIN → new card number, ₹5,000 opening balance
- **Balance Enquiry, Withdraw, Deposit, Fast Cash, Transfer, Mini Statement, Change PIN**
- **Rules like a real ATM:** 3 wrong PINs = card blocked (unblock with name + new PIN), ₹40,000 daily withdrawal limit, 5-minute session timeout, note breakdown on withdrawal receipts
- **English / हिंदी** switch on screen
- **Demo account (try it now):** Card `1234 5678 9012 3456`, PIN `1234`
- All accounts and transactions are saved in your browser (localStorage) — works offline, just open `index.html` in any browser. No install, no build step, no server.

## Run it

Double-click `index.html`, or open it from the live link below.

## Live link

https://aryanrana507.github.io/atm-machine/

## Files

- `index.html` — the whole ATM (HTML + CSS + JS in one file)
