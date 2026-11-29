# The Cynosure Bakery & Patisserie — Website Guide

A single-file vanilla HTML/CSS/JS storefront for **The Cynosure Bakery & Patisserie** (100% eggless home bakery in Jalandhar, Punjab), featuring the 4-category parallax hero slider, smooth-scrolling product menu, Quick View modal, persistent Cart, 3-step Checkout, Payment Provider adapter, and Cynosure Points loyalty system.

> **Important — Front-End Demo Notice**
> This build is a **front-end demo**. Cart state (`cyn_cart_v1`), customer details (`cyn_user_v1`), order history (`cyn_orders_v1`), and the Cynosure Points ledger (`cyn_points_v1`) are stored locally in the browser's `localStorage`. Mobile OTP verification displays a simulated 4-digit demo OTP in a toast notification, and online payments default to `PAYMENT_MODE: "demo"` (no real money is charged).
>
> Append `?demo=1` to the site URL to enable **Demo Controls** (mark orders Paid / Delivered / Cancelled to test the full Cynosure Points lifecycle) and sample prices for items that currently have `null` prices.

---

## 1. Owner Configuration Checklist (Edit in `index.html`)

All editable business data lives in one clearly labelled block at the very top of the `<script>` tag in `index.html` (`CONFIG` and `PRODUCTS`). Replace the following placeholders before going live:

1. **Product Prices (`PRODUCTS` array)**
   - Currently only **Slow-Fermented Sourdough** (`140`, approx) and **Whole Wheat Brown Bread** (`60`, approx) have confirmed prices.
   - All other items have `price: null` (which renders `"Price on request"` and an `"Ask on WhatsApp"` button). Replace `null` with exact rupee amounts (e.g. `650`, `1200`) whenever ready.
   - Confirm cake variant sizes (`"500 g"` / `"1 kg"`) and dessert jar flavours (`"Tiramisu"` / `"Tres Leches"`).
2. **UPI Details (`CONFIG`)**
   - `UPI_ID`: Replace `"REPLACE_WITH_CLIENT_UPI_ID"` with your real merchant/business UPI ID (e.g. `cynosurebakery@okhdfcbank`).
   - `UPI_NAME`: Confirm `"Cynosure Bakery"`.
3. **FSSAI Licence Number (`CONFIG.FSSAI_NO`)**
   - Currently `""` (hidden from footer). Enter your 14-digit FSSAI registration/licence number to display `"FSSAI Lic. No. ..."` in the footer automatically.
4. **Delivery Rules & Slots (`CONFIG`)**
   - `DELIVERY_FEE_RS`: Currently `0` (Free). Set a flat rupee delivery fee if applicable.
   - `FREE_DELIVERY_ABOVE_RS`: Currently `null`. Set a threshold (e.g. `750`) for automatic free delivery above that subtotal.
   - `MIN_ORDER_RS`: Currently `0`. Set a minimum order subtotal if required.
   - `DELIVERY_AREAS`: Currently `["Ramneek Avenue", "Pathankot Bypass", "Model Town", "Other (Jalandhar)"]`.
   - `TIME_SLOTS`: Confirm slot labels/timings (currently `["Morning", "Afternoon", "Evening"]`).
   - `CAKE_LEAD_DAYS`: Currently `1` (earliest date for orders with a cake is tomorrow).
5. **Cynosure Points Rules (`CONFIG`)**
   - `POINT_VALUE_RS`: `0.2` (5 points = ₹1).
   - `EARN_RS_PER_POINT`: `5` (1 point earned per ₹5 spent on goods after discount).
   - `MIN_REDEEM_POINTS`: `50` (minimum points required to redeem).
   - `REDEEM_STEP_POINTS`: `5`.
   - `MAX_REDEEM_PERCENT`: `30` (maximum 30% of subtotal payable via points).
6. **Product Cutout Photos (`public/assets/`)**
   - Every product loads `assets/<imageId>.webp`, falling back to `assets/<imageId>.png`, and showing a built-in bakery icon placeholder if neither file exists.
   - To add photos later with **zero code changes**, drop transparent WebP or PNG cutouts into `public/assets/` using the exact `imageId` names from `PRODUCTS`:
     - Breads: `sourdough-boule`, `bread-bag-logo`, `bread-seeded-loaf`, `milk-bread`, `pistachio-bun`, `croissant`
     - Cakes: `cake-blueberry`, `cake-kiwi-pomegranate`, `cake-mango`, `cake-white-rosette`, `cake-caramel-nut`, `cheesecake-ny`
     - Desserts: `brownie-slice`, `donut-glazed`, `dessert-jar-logo`, `tartlet-fruit`, `madeleines`, `cheesecake-cold`
     - Savoury: `focaccia-veg`, `cheese-garlic-bread`, `bun-stuffed`, `savoury-bake`

---

## 2. Implementing Live Razorpay Payments

Never place `RAZORPAY_KEY_SECRET` in front-end code. When switching `CONFIG.PAYMENT_MODE` from `"demo"` to `"razorpay"` and setting your live `CONFIG.RAZORPAY_KEY_ID`, implement these two backend endpoints at `CONFIG.API_BASE` (`/api`):

### Endpoint 1: `POST /api/create-order`
Creates a Razorpay order server-side using the official `razorpay` Node SDK and returns `{ order_id, amount, currency }`.

```js
// Example Express / Vercel Serverless route: POST /api/create-order
import Razorpay from 'razorpay';

const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_KEY_ID,
  key_secret: process.env.RAZORPAY_KEY_SECRET,
});

export async function createOrderHandler(req, res) {
  const { amountInPaise, receiptId, notes } = req.body;
  // IMPORTANT: Re-calculate amount server-side from your product catalogue & points DB!
  const order = await razorpay.orders.create({
    amount: Math.round(amountInPaise),
    currency: 'INR',
    receipt: receiptId,
    notes,
  });
  res.json({ order_id: order.id, amount: order.amount, currency: order.currency });
}
```

### Endpoint 2: `POST /api/verify-payment`
Verifies the HMAC-SHA256 signature returned by Razorpay Checkout before marking an order `paid` and releasing earned Cynosure Points.

```js
// Example Express / Vercel Serverless route: POST /api/verify-payment
import crypto from 'crypto';

export async function verifyPaymentHandler(req, res) {
  const { razorpay_order_id, razorpay_payment_id, razorpay_signature, cynOrderId } = req.body;
  const expected = crypto
    .createHmac('sha256', process.env.RAZORPAY_KEY_SECRET)
    .update(`${razorpay_order_id}|${razorpay_payment_id}`)
    .digest('hex');

  if (expected !== razorpay_signature) {
    return res.status(400).json({ verified: false, error: 'Invalid payment signature' });
  }

  // Persist paid status & release pending points for cynOrderId in your database here
  return res.json({ verified: true, payment_id: razorpay_payment_id });
}
```

---

## 3. Going Live Checklist

- [ ] Replace all `null` prices in `PRODUCTS` with confirmed bakery prices.
- [ ] Set real `UPI_ID`, `DELIVERY_FEE_RS`, `FREE_DELIVERY_ABOVE_RS`, `MIN_ORDER_RS`, `TIME_SLOTS`, and `FSSAI_NO` in `CONFIG`.
- [ ] Drop remaining transparent product cutouts into `public/assets/<imageId>.webp`.
- [ ] Set up a Razorpay business account and deploy server-side `/api/create-order` + `/api/verify-payment` with webhook verification, then switch `CONFIG.PAYMENT_MODE` to `"razorpay"`.
- [ ] Connect a real database (e.g., Cloud Firestore or PostgreSQL) to persist orders, validate prices server-side, and maintain authoritative Cynosure Points balances.
- [ ] Replace the simulated demo OTP dialog with real SMS / WhatsApp OTP authentication (e.g., Firebase Phone Auth or MSG91).
- [ ] Add refund, cancellation, privacy, and allergy policy pages as required by payment gateways.
