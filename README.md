<div align="center">

# 💊 PharmEasy — Pharmaceutical Web Store

### *Bridging the Rural-Urban Medicine Gap with 100% Genuine Healthcare Essentials*

[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.3-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.0%2B-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![PyMongo](https://img.shields.io/badge/PyMongo-4.8.0-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://pymongo.readthedocs.io/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20iPad%20%7C%20Desktop-10847E?style=for-the-badge&logo=devices&logoColor=white)](#-cross-device-responsive-ui)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen?style=for-the-badge)](#)

<p align="center">
  <b>A modern, high-trust digital pharmacy web application built with Python (Flask) and MongoDB.</b><br>
  Engineered to provide doorstep delivery of authentic medicines, healthcare devices, baby care, and ayurvedic remedies across tier-1 cities, remote villages, and rural districts with cold-chain tracking and official GST tax invoices.
</p>

---

</div>

## 📌 Mission & Project Overview

Access to verified, life-saving medicines should never depend on your geographic postal code. In tier-3 towns and rural villages, patients frequently endure hours of transit only to encounter stockouts, unregulated pricing, or counterfeit pharmaceuticals.

**PharmEasy** eliminates this disparity:
- **100% Genuine Direct Sourcing**: Direct partnerships with WHO-GMP certified manufacturers (Cipla, Sun Pharma, Dr. Morepen, Dabur).
- **Cold-Chain Transit Protection**: 2°C–8°C insulated transport monitoring for temperature-sensitive essentials like insulin and biologicals.
- **Official GST Tax Invoices**: Automated, itemized, downloadable and printable tax invoices compliant with national healthcare regulations.
- **Universal Cross-Device Usability**: Pixel-perfect accessibility across 320px mobile phones, iPad/tablets, and high-resolution desktop displays.

---

## 🏛️ System Architecture

```mermaid
flowchart LR
    subgraph ClientLayer["🖥️ Client Interface (Cross-Device)"]
        Mobile["📱 Mobile Phones<br/>(320px – 767px)"]
        Tablet["📟 Tablets & iPads<br/>(768px – 1024px)"]
        Desktop["💻 Desktops & Laptops<br/>(1025px+)"]
    end

    subgraph Frontend["🎨 Presentation Layer"]
        Templates["Jinja2 HTML5 Templates<br/>(Apple Minimalist UI)"]
        Styles["CSS3 Responsive Styles<br/>(Teal & Mint Palette)"]
        Scripts["Vanilla JavaScript (ES6+)<br/>(Interactive Drawers & Modals)"]
    end

    subgraph Backend["⚙️ Application Server (Python / Flask)"]
        Router["Flask Routing & Controllers<br/>(app.py)"]
        Auth["Werkzeug Security<br/>(scrypt Password Hashing)"]
        SessionMgr["Session & Flash Engine<br/>(Role-Based Access Control)"]
    end

    subgraph Database["🗄️ Persistence Layer (MongoDB)"]
        DB[(pharmacy_db)]
        CollUsers["users"]
        CollProducts["products"]
        CollCart["cart"]
        CollWishlist["wishlist"]
        CollOrders["orders"]
        CollMessages["messages"]
    end

    Mobile --> Templates
    Tablet --> Templates
    Desktop --> Templates
    Templates --> Router
    Styles --> Templates
    Scripts --> Templates
    Router --> Auth
    Router --> SessionMgr
    Router --> DB
    DB --> CollUsers
    DB --> CollProducts
    DB --> CollCart
    DB --> CollWishlist
    DB --> CollOrders
    DB --> CollMessages
```

---

## ✨ Key Features

| Feature | Category | Description |
|---|---|---|
| 🛒 **Live E-Commerce Catalog** | Shopping | Browse products by Category (*Personal Care*, *Healthcare Devices*, *Health Food*, *Ayurvedic Care*) and Sub-Categories. |
| 🔍 **Live Keyword Search** | Discovery | Real-time full-text search across medicine brand names, categories, and medical indication details. |
| 🧾 **Printable GST Tax Invoice** | Compliance | Dedicated `/bill/<order_id>` printable tax receipt with 18% GST breakdown, pharmacy license, and one-click `window.print()`. |
| 🛍️ **Smart Cart & Wishlist** | User Experience | User-isolated persistent cart with live quantity modification, subtotal calculation, and instant move-to-wishlist. |
| 💳 **Multi-Payment Checkout** | Ordering | Complete checkout system with Cash on Delivery (COD), UPI / QR, Credit/Debit Cards, and Net Banking. |
| 🩺 **Doctor Insights & Articles** | Health Education | Curated medical articles and interactive modal popups authored by certified healthcare practitioners. |
| 🤝 **2x2 Bento Partners Portal** | Alliance | Dedicated `/partner` page showcasing certified brand alliances (Cipla, Dr. Morepen, Dabur, Sun Pharma). |
| 🛡️ **Admin Analytics Suite** | Administration | Protected `/admin` control room: live revenue counters, product catalog manager (Add/Edit/Delete), customer orders, and contact inbox. |
| 📱 **Mobile & iPad Drawer** | Responsiveness | 1024px hamburger navigation drawer with backdrop click-outside auto-close, Escape key dismiss, and 44px touch targets. |

---

## 📸 Screenshots

<div align="center">

| 🏠 Home Page Hero & Catalog | 🔍 Live Medicine Search |
|:---:|:---:|
| ![Home Page](assets/screenshots/home.png) | ![Search Page](assets/screenshots/search.png) |
| **🍎 Apple-Inspired Hero Banner & Featured Medicines** | **⚡ Real-Time Multi-Attribute Product Filtering** |

| 🛍️ Pharmaceutical Store Catalog | 📖 About Page & Doctor Insights |
|:---:|:---:|
| ![Store Page](assets/screenshots/store.png) | ![About Page](assets/screenshots/about.png) |
| **📦 Dynamic Category Pills & Verified Product Cards** | **🩺 Healthcare Mission & Verified Doctor Insights** |

| 🤝 2x2 Bento Partners Grid | 📱 100% Responsive Mobile / iPad View |
|:---:|:---:|
| ![Partners Page](assets/screenshots/partners.png) | ![Mobile View](assets/screenshots/mobile-view.png) |
| **🏛️ Verified Alliances (Cipla, Sun Pharma, Dabur)** | **📲 Smooth Slide-Out Drawer & 0px Horizontal Overflow** |

</div>

> [!TIP]
> **Adding Your Own Screenshots**: Save your visual captures into the `assets/screenshots/` folder matching the filenames above (`home.png`, `search.png`, `store.png`, `about.png`, `partners.png`, `mobile-view.png`). They will automatically render in this table!

---

## 💻 Prerequisites & Software Installation

Follow these exact click-by-click instructions before starting the project.

### 1. Python (3.10, 3.11, or 3.12)

1. Open your browser and navigate to: **[python.org/downloads](https://www.python.org/downloads/)**
2. Click the bright yellow **"Download Python"** button.
3. Open the downloaded installer file (`python-3.12.x-amd64.exe`).
4. **CRITICAL STEP**: On the very first screen of the installer:
   - ✅ **CHECK** the checkbox labeled: **`Add python.exe to PATH`** (at the bottom).
5. Click **"Install Now"** (the top option).
6. Wait for the progress bar to finish, then click **"Close"**.

> [!WARNING]
> **WHAT NOT TO DO**:
> - ❌ **DO NOT** click "Install Now" without checking **"Add python.exe to PATH"**. If you forget this checkbox, your terminal will report `python: command not found`.
> - ❌ **DO NOT** install Python from the Windows Microsoft Store, as it often isolates paths and breaks virtual environments. Always use the official installer from `python.org`.

---

### 2. MongoDB Community Server & Compass

1. Navigate to: **[mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)**
2. Select the current version, platform (**Windows**), package (**msi**), and click **"Download"**.
3. Launch the downloaded `.msi` file.
4. Click **"Next"** -> Accept license terms -> Select **"Complete"** installation type.
5. In the Service Configuration window:
   - ✅ Keep **"Install MongoDB as a Service"** checked.
   - ✅ Keep **"Run service as Network Service user"** selected.
6. In the MongoDB Compass window:
   - ✅ Keep **"Install MongoDB Compass"** checked (GUI client to inspect your database visually).
7. Click **"Next"** -> **"Install"** -> When finished, click **"Finish"**.

> [!WARNING]
> **WHAT NOT TO DO**:
> - ❌ **DO NOT** uncheck "Install MongoDB as a Service". Keeping it checked ensures MongoDB runs automatically in the background on port `27017` without requiring manual startup scripts.

---

### 3. Visual Studio Code

1. Download and install **[VS Code](https://code.visualstudio.com/)**.
2. Launch VS Code.
3. Open the Extensions Marketplace by pressing <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>X</kbd> (or <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>X</kbd> on macOS).
4. In the search box, type: `Python`
5. Locate the official extension by **Microsoft** and click the blue **"Install"** button.

---

## 🚀 Opening & Running the Project in VS Code

### Quick Setup Flowchart

```mermaid
flowchart TD
    Start([📥 Project Acquired]) --> Extract[📂 Extract ZIP or Git Clone]
    Extract --> OpenVSCode[💻 Open Folder in VS Code]
    OpenVSCode --> TrustAuthor[🛡️ Click 'Yes, I trust the authors']
    TrustAuthor --> OpenTerminal[⌨️ Open Terminal: Ctrl + `]
    OpenTerminal --> CreateVenv[📦 Create Virtual Environment: python -m venv venv]
    CreateVenv --> ActivateVenv[⚡ Activate venv: .\\venv\\Scripts\\Activate.ps1]
    ActivateVenv --> VerifyVenv{Is '(venv)' visible in prompt?}
    VerifyVenv -- No --> SetPolicy[⚙️ Run: Set-ExecutionPolicy -Scope CurrentUser RemoteSigned]
    SetPolicy --> ActivateVenv
    VerifyVenv -- Yes --> InstallReq[📥 Run: pip install -r requirements.txt]
    InstallReq --> SeedDB[🌱 Run: python seed_db.py]
    SeedDB --> RunApp[🚀 Run: python app.py]
    RunApp --> Browse([🌐 Open http://127.0.0.1:5000])
```

---

### Step-by-Step Execution Guide

#### Step 1: Download & Extract the Codebase
- If downloading as a ZIP: Right-click the ZIP archive -> Click **"Extract All..."** -> Choose a permanent folder (e.g., `C:\Projects\pharmaceutical-web-store-python`).
- If cloning via Git:
  ```bash
  git clone https://github.com/<your-username>/pharmaceutical-web-store-python.git
  ```

> [!WARNING]
> **WHAT NOT TO DO**:
> - ❌ **DO NOT** run the code directly from inside Windows File Explorer's compressed zip preview! You MUST extract all files to a real folder first.

---

#### Step 2: Open Folder in VS Code
1. Open VS Code.
2. Click **File** in the top menu -> Click **Open Folder...** (or press <kbd>Ctrl</kbd> + <kbd>K</kbd> then <kbd>Ctrl</kbd> + <kbd>O</kbd>).
3. Navigate to and select the `pharmaceutical-web-store-python` directory.
4. If prompted with *"Do you trust the authors of the files in this folder?"*, click **"Yes, I trust the authors"**.

---

#### Step 3: Open an Integrated Terminal
- Press <kbd>Ctrl</kbd> + <kbd>`</kbd> (backtick, key above Tab).
- Alternatively: In the top menu, click **Terminal** -> **New Terminal**.

---

#### Step 4: Create and Activate Virtual Environment (`venv`)

Run the command corresponding to your operating system:

**Windows (PowerShell - Default in VS Code)**:
```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1
```

> [!TIP]
> **PowerShell Execution Policy Warning**: If you encounter an error stating `cannot be loaded because running scripts is disabled on this system`, run this one-time command in your terminal and press <kbd>A</kbd> for Yes to All:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> .\venv\Scripts\Activate.ps1
> ```

**Windows (Command Prompt / CMD)**:
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**macOS / Linux**:
```bash
python3 -m venv venv
source venv/bin/activate
```

> [!IMPORTANT]
> **WHAT TO CHECK**:
> Your terminal prompt must now show **`(venv)`** at the far left of the command line, for example:
> `(venv) PS C:\Users\...\pharmaceutical-web-store-python>`
>
> ❌ **DO NOT** proceed to install dependencies before verifying that `(venv)` is visible.

---

#### Step 5: Install Required Python Packages

With `(venv)` active, run:
```bash
pip install -r requirements.txt
```

This installs the exact certified dependencies:
- **`Flask==3.0.3`**: Modern WSGI web application framework.
- **`pymongo==4.8.0`**: Official high-performance MongoDB driver.
- **`python-dotenv==1.0.1`**: Environment variable manager.
- **`Werkzeug==3.0.3`**: Enterprise cryptography and password hashing utilities.

---

#### Step 6: Environment Configuration (`.env`)

A `.env.example` template is provided in the repository. The project will run with default local settings, or you can create a `.env` file in the project root:

```ini
# Local MongoDB Connection URI
MONGO_URI=mongodb://localhost:27017/pharmacy_db

# Secret Key for Flask Sessions & CSRF
SECRET_KEY=pharmaceutical_web_store_secret_key_2026

# Application Port & Debug Mode
PORT=5000
DEBUG=True
```

---

#### Step 7: Seed Initial Products & Test Accounts

Run the automated seeder script once to populate MongoDB collections with 18 authentic healthcare medicines and default test accounts:

```bash
python seed_db.py
```

*Expected output:*
```
🌱 Seeding Database: pharmacy_db ...
✅ Cleaned existing collections.
✅ Inserted 2 users (Admin & Customer).
✅ Inserted 18 verified pharmaceutical products across all categories.
🎉 Database seeded successfully!
```

---

#### Step 8: Launch the Application

Start the Flask development server:
```bash
python app.py
```

*Expected terminal output:*
```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
 * Press CTRL+C to quit
```

**To open the website**: Hold <kbd>Ctrl</kbd> and click the `http://127.0.0.1:5000` link in your terminal, or open your web browser and navigate to:
**`http://127.0.0.1:5000`**

---

#### Step 9: Stopping the Server

When you are done testing, return to the VS Code terminal and press:
<kbd>Ctrl</kbd> + <kbd>C</kbd>

---

## 🔑 Default Test Accounts

| Role | Email | Password | Access Privileges |
|---|---|---|---|
| 👑 **Administrator** | `admin@gmail.com` | `admin123` | Full Access: `/admin` Dashboard, Add/Edit Products, Manage Orders, Customer Messages |
| 👤 **Customer** | `user@gmail.com` | `user123` | Storefront: Browse, Add to Cart, Wishlist, Checkout, Download Official Invoices |

> [!NOTE]
> You can also register a brand-new customer account at any time via the **Register** page on the website.

---

## 📁 Project Folder Structure

```
pharmaceutical-web-store-python/
│
├── .env.example                 # Sample environment variables configuration
├── .gitignore                   # Excludes .env, venv/, __pycache__/, IDE files
├── README.md                    # Visual click-by-click documentation
├── requirements.txt             # Python dependency manifest
├── app.py                       # Main Flask web application, routes & logic
├── db.py                        # MongoDB connection client helper
├── seed_db.py                   # Automated database seeder script
├── verify_routes.py             # Automated unit test suite (3 test suites)
│
├── assets/
│   └── screenshots/             # Repository preview images for README
│       ├── .gitkeep
│       ├── home.png
│       ├── search.png
│       ├── store.png
│       ├── about.png
│       ├── partners.png
│       └── mobile-view.png
│
├── static/
│   ├── css/
│   │   ├── style.css            # Storefront Apple-inspired stylesheet
│   │   └── admin_style.css      # Admin dashboard stylesheet
│   ├── js/
│   │   └── script.js            # Frontend JavaScript (drawers, modals, toast)
│   ├── images/                  # Static design graphics & doctor portraits
│   │   ├── doctor_ananya.jpg
│   │   ├── doctor_meera.jpg
│   │   ├── doctor_rajesh.jpg
│   │   ├── pharmacy_hero_poster.jpg
│   │   └── pharmacy_shelves.jpg
│   └── uploads/                 # Local verified medicine product photos
│       ├── accuchek_strips.jpg
│       ├── bp_monitor.jpg
│       ├── bprotin_powder.jpg
│       ├── calcimax_500.jpg
│       ├── coviself_kit.jpg
│       ├── dabur_chyawanprash.jpg
│       ├── glucometer.jpg
│       ├── himalaya_liv52.jpg
│       ├── revital_h.jpg
│       ├── scalpe_plus.jpg
│       └── venusia_max.jpg
│
└── templates/
    ├── base.html                # Main master layout (Navbar, Footer, Modals)
    ├── home.html                # Modern animated hero stage & categories
    ├── shop.html                # Product catalog with category filter pills
    ├── category.html            # Category-filtered medicine view
    ├── search.html              # Full-text keyword search results
    ├── view_product.html        # Detailed product view with indications
    ├── cart.html                # Shopping cart with dynamic GST calculation
    ├── wishlist.html            # Saved products for future purchase
    ├── checkout.html            # Customer delivery address & payment options
    ├── bill.html                # Official printable GST tax invoice
    ├── orders.html              # Customer order history
    ├── about.html               # Healthcare mission & verified doctor insights
    ├── partner.html             # 2x2 Bento grid for certified brand alliances
    ├── contact.html             # Customer support inquiry form
    ├── login.html               # Secure customer & admin sign-in
    ├── register.html            # New patient registration
    ├── profile.html             # Customer account details
    │
    └── admin/
        ├── admin_base.html      # Admin dashboard shell & navigation
        ├── dashboard.html       # Analytics metrics & revenue summaries
        ├── products.html        # Product inventory creation & listings
        ├── update_product.html  # Product editor form
        ├── orders.html          # Order processing & payment verification
        ├── users.html           # Customer account records
        └── messages.html        # Customer support feedback inbox
```

---

## 🛠️ Troubleshooting Guide

| Error / Issue | Why it Happens | Exact Fix (Click-by-Click) |
|---|---|---|
| **`python: command not found`** or **`'python' is not recognized`** | Python was installed without checking the "Add to PATH" option. | 1. Re-run the Python installer.<br>2. Select **"Modify"**.<br>3. Check **"Add python.exe to PATH"** and complete the wizard.<br>4. Restart VS Code. |
| **`PSSecurityException: File cannot be loaded because running scripts is disabled`** | Windows PowerShell blocks local script execution by default. | Run this single command in PowerShell and press <kbd>A</kbd>:<br>`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`<br>Then reactivate: `.\venv\Scripts\Activate.ps1`. |
| **`ModuleNotFoundError: No module named 'flask'`** | You ran `python app.py` globally before activating the virtual environment. | Check if `(venv)` is visible at the start of your terminal prompt. If not, run:<br>`.\venv\Scripts\Activate.ps1`<br>`pip install -r requirements.txt` |
| **`ServerSelectionTimeoutError: No replica set members found`** | MongoDB Community Server is not running in the background. | 1. Press <kbd>Win</kbd> + <kbd>R</kbd>, type `services.msc`, and press <kbd>Enter</kbd>.<br>2. Find **MongoDB Server** in the list.<br>3. Right-click and choose **"Start"** (or in admin PowerShell: `Start-Service MongoDB`). |
| **`OSError: [Errno 48/98/10048] Address already in use`** | Another instance of Flask or a background process is holding port `5000`. | Option A: In VS Code, kill all running terminals.<br>Option B (Windows): Run `Stop-Process -Name python -Force` in PowerShell.<br>Option C: Change port in `.env` to `PORT=5001`. |

---

## 🧪 Automated Testing & Verification

The project includes an automated test suite (`verify_routes.py`) that tests all public routes, customer shopping flows, tax invoice generation, and admin authentication:

```bash
# Run test suite
python verify_routes.py
```

*Expected test results:*
```
...
----------------------------------------------------------------------
Ran 3 tests in 0.583s

OK
```

- **`test_01_public_routes`**: Confirms Home (`/`), Shop (`/shop`), Categories, Search, About (`/about`), Partners (`/partner`), and Contact return HTTP 200 with proper branding and zero broken templates.
- **`test_02_user_login_and_cart_and_order`**: Simulates end-to-end customer lifecycle: Login -> Add to Cart -> View Cart Taxes -> Checkout Placement -> Tax Invoice Generation (`/bill/<order_id>`).
- **`test_03_admin_access`**: Tests role-based security: Admin Login -> Dashboard Metrics -> Product Management -> Order Status Updates -> User Records -> Support Messages.

---

## 👨‍💻 Author & Contact

**Pratik Patil**  
*Full Stack Developer & Pharmaceutical Systems Architect*

<div align="left">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/9patil/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/9patil._/)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/9patil)
[![X (Twitter)](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/9patil_)

</div>

---

<div align="center">

© 2026 Pharmaceutical Web Store | All Rights Reserved! Pratik P. Patil

</div>
