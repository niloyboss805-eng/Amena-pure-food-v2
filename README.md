# আমেনা পিওর ফুড — E-commerce Website

A complete Bengali online shop with an admin panel, built to run **free** and to be managed **entirely from an Android phone**.

**What is included**

- Customer shop (100% Bengali): products, categories, search, cart, quantity change, Cash on Delivery checkout
- Checkout collects: name, mobile number, full address, district (all 64), upazila
- Every order is saved in a real **PostgreSQL database** with a unique 10‑digit order ID
- Admin panel at `/admin` (phone-friendly): dashboard, orders, products (price, stock, photo, show/hide), categories, delivery charge
- Order status: নতুন → নিশ্চিত → প্রক্রিয়াধীন → ডেলিভারিতে → সম্পন্ন (or বাতিল). Cancelling an order puts the stock back automatically
- WhatsApp buttons everywhere use exactly `8801328115153` (`https://wa.me/8801328115153`) with a Bengali pre-filled message
- Secure admin login (password stays on the server, locked after repeated wrong attempts, secure cookie)

**Free services used**

| Part | Service | Cost |
|---|---|---|
| Database | Neon (PostgreSQL) | Free, no credit card |
| Website + server | Render (Web Service) | Free, no credit card |
| Code storage | GitHub | Free |

> **Good to know about the free plan:** Render's free server goes to sleep after 15 minutes without visitors. The next visitor waits about 30–60 seconds while it wakes up, then it is fast again. Your data is **not** lost (it lives in Neon). If this bothers you later, Render's paid plan removes the sleeping.

---

## ⚠️ Before you open the shop to customers

The 12 products come with **sample prices and a stock of 50**. These are only placeholders. Log in to the admin panel and set your **real price and stock** for every product. The dashboard shows a yellow reminder until you press "আমি মূল্য ঠিক করেছি".

---

## Step-by-step deployment (Android phone only)

Use **Chrome** on your phone. Allow about 30–40 minutes. Keep a note app open: you will copy a few values.

### Step 1 — Unzip the project

1. Open the **Files** app (Files by Google).
2. Find `amena-pure-food.zip` (usually in *Downloads*), tap it, then tap **Extract**.
3. You will get a folder with about 15 files (`server.js`, `index.html`, `package.json` …). Remember where it is.

### Step 2 — Create the free database (Neon)

1. Open **https://neon.tech** and tap **Sign up**. Sign up with Google or email.
2. Create a project: name it `amena`, choose the region **Singapore** (closest to Bangladesh) if offered, then **Create**.
3. On the project page tap **Connect** (or "Connection details").
4. You will see a connection string that starts with `postgresql://`. Make sure the **password is visible** in it (not hidden by dots), then tap the **copy** button.
5. Paste it into your note app. This is your **DATABASE_URL**. Keep it secret.

### Step 3 — Put the code on GitHub

1. Open **https://github.com** and sign up (free). Verify your email.
2. Tap the **+** at the top → **New repository**.
3. Repository name: `amena-pure-food`. Choose **Private**. Tap **Create repository**.
4. On the new empty repository page, tap the link **uploading an existing file**.
5. Tap **choose your files**. In the file picker, open the extracted folder, long‑press one file, then select **all files** (select‑all option in the top menu) and tap **Open/Select**.
6. Wait until all files show in the list (you should see `server.js`, `package.json`, `index.html`, `admin.html`, `app.js`, `admin.js`, `style.css`, `admin.css`, `manifest.json`, `admin-manifest.json`, `icon-192.png`, `icon-512.png`, `README.md`, `env-example.txt`).
7. Scroll down and tap **Commit changes**.

> If your phone's picker will not let you select many files at once, upload them in two or three rounds (repeat steps 4–7 using **Add file → Upload files**).

### Step 4 — Publish the website (Render)

1. Open **https://render.com** and tap **Get Started**. Choose **Sign in with GitHub** and allow access.
2. Tap **New +** → **Web Service**.
3. Choose **Build and deploy from a Git repository**, then select your `amena-pure-food` repository (if it is not listed, tap *Configure account* and allow access to that repository).
4. Fill in the form:
   - **Name:** `amena-pure-food` (this becomes your address, e.g. `amena-pure-food.onrender.com`)
   - **Region:** Singapore
   - **Branch:** `main`
   - **Runtime / Language:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** **Free**
5. Scroll to **Environment Variables** and add these four (tap *Add Environment Variable* each time):

   | Name | Value |
   |---|---|
   | `DATABASE_URL` | the Neon connection string from Step 2 |
   | `ADMIN_USERNAME` | a username you choose, e.g. `amena_owner` |
   | `ADMIN_PASSWORD` | a **strong password**, at least 8 characters (use 12+, mix letters, numbers, symbols) |
   | `SESSION_SECRET` | any long random text, 40+ characters (mash the keyboard; you never need to remember it) |

   Write your `ADMIN_USERNAME` and `ADMIN_PASSWORD` in your note — you will need them to log in.
6. Tap **Create Web Service** (or **Deploy**). Wait 3–5 minutes. When the log says **Your service is live** the site is ready.
7. Tap the `https://….onrender.com` address at the top. Your shop opens. The 12 products appear.

### Step 5 — First login and setup

1. Open `https://YOUR-ADDRESS.onrender.com/admin`.
2. Log in with the username and password you set in Render.
3. **Install it like an app:** in Chrome tap **⋮ → Add to Home screen**. You now have an admin icon on your phone.
4. Go to **পণ্য** (Products). Tap each product to set the **real price, quantity unit (e.g. ১ কেজি), stock**, and add a **photo** (tap *ছবি বাছুন* — you can pick from the gallery or take a photo; it is shrunk automatically).
5. Go to **সেটিংস** (Settings) to set a **delivery charge** if you charge one (0 = none).
6. Back on **হোম**, tap **আমি মূল্য ঠিক করেছি**.

### Step 6 — Make a test order

1. Open the shop address in another tab, add a product, and place an order with your own phone number.
2. In the admin app open **অর্ডার** → the order appears at the top with name, phone, full address, products, quantities, total and order ID.
3. Change its status, then delete the test order with **অর্ডার মুছুন** (stock is put back automatically).

🎉 You are live. Share your shop link on Facebook/WhatsApp.

---

## Daily use (admin app)

- **হোম:** new orders, today's orders, sales, low-stock list
- **অর্ডার:** tap an order to open it. Buttons: 📞 call the customer, 💬 WhatsApp the customer, change status, add your own note. Filter by status or search by order ID / name / phone
- **পণ্য:** add / edit / hide / delete products, upload photos, update stock. *"দোকানে দেখান"* off = hidden from customers but not deleted
- **ক্যাটাগরি:** add, rename or delete categories
- Stock reduces automatically when a customer orders. Orders cannot exceed stock.

## How to change your admin password

1. Open Render → your service → **Environment**.
2. Edit `ADMIN_PASSWORD` → **Save changes**. Render restarts the service.
3. The new password works at once and every old login on every device is signed out.

## Custom domain (optional)

Render → your service → **Settings → Custom Domains**. Buy a domain from any registrar and follow Render's instructions.

## Troubleshooting

| Problem | Fix |
|---|---|
| Site takes a minute to open | Free server was asleep. Wait; it is normal on the free plan |
| Render log says `DATABASE_URL is not set` | Add the environment variables (Step 4.5), then **Manual Deploy → Deploy latest commit** |
| Log says `Could not set up the database` | The Neon connection string was copied wrongly. Copy it again and make sure it includes the password and starts with `postgresql://` |
| Cannot log in | Check `ADMIN_USERNAME` / `ADMIN_PASSWORD` in Render (case sensitive). After 8 wrong tries wait 15 minutes |
| Photo will not upload | Choose a normal photo (JPG/PNG/WebP). Very large photos are shrunk automatically |
| Changed code on GitHub but site did not change | Render redeploys automatically after each commit; check the **Events/Logs** tab |

## Backups

Neon keeps your data safe, but make a habit of not relying on one place only. In the admin **অর্ডার** screen your orders are always visible; consider screenshotting important monthly totals. (Neon's free plan has limited history; upgrade if the business grows.)

## Security notes

- Passwords are never stored in the code or GitHub — only in Render's environment settings.
- Customers cannot change prices: the server always uses the price from the database.
- Admin pages require a signed, HttpOnly, SameSite=Strict cookie; login attempts are rate-limited.
- Orders are rate-limited per visitor and protected by a hidden anti-spam field.

## Technical details (for developers)

- Node.js ≥ 18, Express, `pg` (PostgreSQL). Only two dependencies.
- Tables are created automatically on first start (`categories`, `products`, `orders`, `order_items`, `settings`). Product photos are stored in the database (resized in the browser to ≤ ~500 KB).
- Environment variables: see `env-example.txt`.

Run locally:

```bash
npm install
export DATABASE_URL='postgresql://user:pass@localhost:5432/amena'
export ADMIN_USERNAME=owner ADMIN_PASSWORD='a-strong-password' SESSION_SECRET='a-long-random-text-32-chars-min'
npm start      # http://localhost:3000  and  /admin
```

Files: `server.js` (API + database), `index.html` `style.css` `app.js` (shop), `admin.html` `admin.css` `admin.js` (admin panel), `manifest.json` `admin-manifest.json` + icons (install as app).
