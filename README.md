# PLAZ React UI Prototype

A frontend-only React prototype for the four PLAZ roles:
- Customer
- Seller
- Delivery Partner
- Admin

## Requirements
- Node.js 18+ (recommended)
- npm

## Run locally
1. Extract this ZIP folder.
2. Open the extracted `PLAZ_React_Prototype` folder in VS Code.
3. Open Terminal in that folder.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL shown by Vite (usually `http://localhost:5173`).

## Try the prototype
Use the role switcher in the top bar to switch between Customer, Seller, Delivery Partner and Admin. Use the left navigation to explore each role. Buttons show demo feedback; sample product/order data is stored only in frontend state.

## Important limitations
This is a UI prototype, not the production PLAZ application. It does not include:
- Real login, registration or role-based server authorisation
- MongoDB connection or persistent data
- Payment gateway, refunds or actual settlement processing
- Live maps, GPS, QR/barcode camera scanning or logistics APIs
- Real SMS/email/WhatsApp notifications
- Real file uploads or verification review storage

The figures, orders, sellers, statuses and dates are illustrative sample data. The commission figures are examples only and must not be treated as agreed business rules.

## Planned MERN connection
When backend development begins, replace sample arrays/state with API calls from the Node.js/Express backend and persist data in MongoDB. Keep all role permissions enforced by the backend, not only by hiding frontend navigation.
