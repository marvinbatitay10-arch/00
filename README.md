# C'JUDE CO. local store

## Run locally

1. Open a terminal in this folder.
2. Run `python server.py` (no extra packages are required).
3. Open `http://localhost:3000`.

Node.js users can alternatively run `npm start`.

To test from a phone on the same Wi-Fi network, find the computer's IPv4
address with `ipconfig`, for example `192.168.1.25`, and open
`http://192.168.1.25:3000` on the phone. Allow Python through Windows
Firewall on private networks when prompted. The phone and computer must be
connected to the same Wi-Fi; guest Wi-Fi may block device-to-device access.

The API creates `data/store.json` on first run. Customer passwords are stored as
scrypt hashes and login sessions are server-issued bearer tokens. Set
`OWNER_PASSWORD` before starting the server to replace the development owner
password (`owner54321`).

The checkout address is intentionally selection-based. The local location
catalog currently covers Metro Manila, Cebu, Davao del Sur, and Laguna. Add
additional validated PSGC records to `locations` in `server.js` before enabling
those delivery areas.

GCash remains a payment method with a reference-number capture. A real GCash
merchant checkout must be connected through an approved GCash/PayMongo merchant
account and server-side credentials; those credentials must never be placed in
`app.js`.
