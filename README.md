🌿 FRESH HARVEST GROCERY: FULL-STACK TECHNICAL SPECIFICATION
1. PROJECT OVERVIEW & ARCHITECTURE
Fresh Harvest Grocery is a premium, high-performance e-commerce platform for fresh foods. The system is distributed across two separate Node.js applications to ensure speed and stability.

Service A (Main E-Commerce Hub): Built with Node.js, Express, EJS, and MongoDB. Handles the UI, database, Admin Dashboard, manual M-Pesa verification logic, and native WhatsApp WebSockets (via a Suhail MD session).

Service B (Mailer Microservice): A standalone Express server running on a separate port/host. It holds hardcoded HTML email templates and uses the Brevo SMTP API to send all transactional and marketing emails.

2. DESIGN SYSTEM & UI RULES
The UI must be an ultra-fast, high-contrast, modern e-commerce standard. The visual focus is 100% on the vivid colors of the food.

Background: Clean Off-White/Light Gray (#F8FAFC or #F9F9F9) for the main body (<body>). Do not use background images.

Primary Accent: Deep Forest Green (#166534). Used for the main navigation bar, footer, hover states, and primary Call-To-Action (CTA) buttons.

Secondary Accent: Warm Bronze/Gold (#AC8C5D) for highlighting discounts, loyalty coins, or "You Might Like" badges.

UI Components: Product cards and modals use solid white (#FFFFFF) backgrounds with subtle drop-shadows (box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1)). Sharp, clean corners with a slight 8px border-radius.

Responsiveness: Mobile-first design. The desktop header must collapse into a clean, slide-out white hamburger menu for mobile users.

3. DATABASE SCHEMA (MONGODB / MONGOOSE)
Users: _id, fullName, email, password (bcrypt), phone (254 format), isEmailVerified (Boolean), isPhoneVerified (Boolean), walletCoins (Number), role ('user' or 'admin').

Products: _id, title, category (Enum: Vegetables, Fruits, Cereals, Dairy & Eggs, Spices), price (KSH), stockQty, description, images (Array of Cloudinary URLs).

Orders: userId, items (Array of objects), totalAmount, status (Pending Verification / Processing / En-Route / Delivered).

deliveryData: { landmark, building, receiverPhone, coords }.

mpesaData: { providedCode: String, rawMessage: String } (What the user pastes during checkout).

trackingTimeline: Array of objects [{ status: String, time: Date, note: String }].

Settings: _id, configName, value. (Used to store the WhatsApp Session Base64 string).

4. WHATSAPP ENGINE & INTERACTIVE BUTTONS
The system connects to WhatsApp natively using @whiskeysockets/baileys, bypassing QR code generation by hydrating a session string generated externally via Suhail MD.

Session Hydration: The Admin dashboard (/admin/settings/whatsapp) has an input field. The Admin pastes the SUHAIL_..._ewo... string. The backend extracts the Base64 portion (starting with ewo), saves it to the MongoDB Settings collection, and uses it to authenticate the Baileys WebSocket connection.

Interactive UI Buttons: Standard text links are not used. The system must send WhatsApp Interactive Messages (Template Buttons) so the user sees a clickable native UI button (e.g., [ ↗ Track Order ]).

Developer Instruction for Buttons: Use the Baileys interactive message payload.

JavaScript
// Example Payload for Developer
const buttonMessage = {
    text: "*📦 ORDER UPDATE*\n\nYour order ORD-123 is out for delivery.",
    footer: "Fresh Harvest Grocery",
    templateButtons: [
        { index: 1, urlButton: { displayText: 'Track it today', url: 'https://freshharvest.app/track/ORD-123 ' } }
    ]
}
await sock.sendMessage(userJid, buttonMessage);
5. AUTHENTICATION & VERIFICATION FLOW
Users cannot check out until their account is verified.

Registration: User signs up on /register.

Email Verification: Service A securely pings Service B (Mailer) to send an ultra-modern HTML email with a unique verification link.

WhatsApp OTP: Service A sends a 6-digit OTP via WhatsApp. User inputs this on the website to verify their phone.

6. THE SHOPPING EXPERIENCE & SMART CART
Product Interaction: Clicking a product does not load a new page. It opens a JS Modal showing high-res Cloudinary images, description, and quantity controls.

Smart Cart (Local Storage): A side-drawer popup. Cart state is managed in the browser's localStorage and synced with the backend upon checkout.

"You Might Like" Upsell Engine: At the bottom of the Cart Drawer, a JS setInterval runs every 10 seconds. It randomly selects a product not currently in the cart, applies a CSS fade transition, and displays it as a quick-add suggestion.

7. CHECKOUT & MANUAL M-PESA VERIFICATION FLOW
Delivery Input: User provides map coordinates, nearest landmark, and receiver's phone number on the /checkout page.

Payment Instructions UI: The UI explicitly displays the payment instructions loaded from the .env file (e.g., "Please send KSH 1500 to 0113 323 234. Confirmation Name: Peter Wekulo").

User Input: Below the instructions, there is a text input field where the user must paste either the exact 10-digit M-Pesa confirmation code or the entire M-Pesa SMS message.

Order Placement: The user clicks "Confirm Order". The order is saved to MongoDB with the status "Pending Verification", attaching the user's pasted code to the mpesaData object.

Admin Alert: The system instantly fires a WhatsApp alert to the Admin's device: *🚨 NEW ORDER PLACED* \n\n *Amount:* KSH 1500 \n *Code Provided:*  [PASTED_CODE]  \n\n _Please check your M-Pesa and approve the order in the dashboard._

8. ADMIN DASHBOARD & PRODUCT PIPELINE
Protected by isAdmin() middleware.

Order Approval: Admin logs into /admin/orders. They see the pending order and the code the user provided. The Admin manually checks their phone/M-Pesa app to confirm the funds arrived. If valid, they click "Approve", changing the status to "Processing" and triggering the confirmation email/WhatsApp to the user.

Order Tracking: Admin manually updates order statuses (e.g., "Left packing station via Rider John"). Submitting this form pushes the update to the MongoDB trackingTimeline array and instantly sends an Interactive WhatsApp Button message to the user linking to their live tracking page.

Image Pipeline (Cropper.js -> Cloudinary): When adding a product, the Admin uploads an image. A frontend modal using Cropper.js forces the Admin to crop the image to a perfect 1:1 square. The cropped Base64 string is sent to the Node backend, uploaded via the Cloudinary SDK, and the secure URL is saved to MongoDB.

9. MAILER MICROSERVICE (SERVICE B)
A separate Node.js/Express server dedicated purely to formatting and sending emails via Brevo.

Authentication: Rejects any request that does not include the shared MICROSERVICE_API_KEY in the headers.

Automated Emails: EJS templates for Welcome, Receipts, and Tracking live in this repository. Service A sends the raw JSON variables, and Service B renders the HTML.

Manual Broadcasts: Admin navigates to /admin/emails in Service A, pastes raw HTML, and selects recipients. Service A POSTs the raw HTML to Service B, which pushes the broadcast out via Brevo.

10. ENVIRONMENT CONFIGURATIONS (.env)
Service A (Main App) .env File:

Code snippet
# Core
PORT=3000
NODE_ENV=development
CLIENT_URL=http://localhost:3000

# Database & Security
DATABASE_URL=mongodb://127.0.0.1:27017/freshharvest
JWT_SECRET=super_secure_random_string_here
SESSION_SECRET=another_secure_random_string

# Admin Root Credentials
ADMIN_USERNAME=admin
ADMIN_PASSWORD=secure_password_here

# Manual Payment Details (Displayed on Checkout)
PAYMENT_PHONE_NUMBER="0113 323 234"
PAYMENT_RECEIVER_NAME="Peter Wekulo"

# Microservice & Cloudinary
MAILER_URL=http://localhost:4000/api/send
MICROSERVICE_API_KEY=shared_secret_key_between_servers
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
Service B (Mailer Microservice) .env File:

Code snippet
# Core
PORT=4000
NODE_ENV=development

# Authentication
MICROSERVICE_API_KEY=shared_secret_key_between_servers

# Brevo SMTP API
BREVO_API_KEY=xkeysib-your_brevo_api_key_here
SENDER_EMAIL=orders@freshharvest.app
SENDER_NAME="Fresh Harvest"
REPLY_TO_EMAIL=admin@freshharvest.app
This is complete, accurate, and ready to code.


13. COMPREHENSIVE ROUTE & PAGE MAP
A. Public & E-Commerce Pages

GET / (Home/Landing): The main storefront displaying all product categories and the hero banner.

GET /category/:slug: Filters the main storefront grid to show only products within a specific category (e.g., Vegetables).

GET /checkout: The dedicated checkout page where users input delivery details and receive manual M-Pesa payment instructions.

GET /track/:orderId: A public, read-only timeline page where users can view live updates on their specific order, alongside dynamic product suggestions.

UI Component: Product Modal: A pop-up over the current page displaying a product's full description, price, stock quantity, and Cloudinary images.

UI Component: Smart Cart Drawer: A slide-out sidebar accessible from any page to manage quantities and view the "You Might Like" upsell suggestions.

B. User Authentication & Account Pages

GET /register: The form for new users to create an account (Name, Email, Phone, Password).

GET /login: The standard login form for returning customers.

GET /verify-phone: The form where users input the 6-digit WhatsApp OTP to activate their account for checkout.

GET /forgot-password: A simple form to request a password reset link via email.

GET /reset-password/:token: The secure page where users type and confirm their new password.

GET /account: The user's private dashboard to view order history, update their profile icon, and check their accumulated Loyalty Coins.

C. Admin Dashboard Pages (Protected)

GET /admin/login: A completely separate, secure login page exclusively for the system administrator.

GET /admin (Main Dashboard): The high-level overview showing total sales, pending orders awaiting M-Pesa verification, and quick stats.

GET /admin/orders: The master list of all orders, where the admin verifies manual M-Pesa payments and inputs live tracking timeline updates.

GET /admin/products: The inventory management interface featuring the Cropper.js upload tool to add, edit, or delete items.

GET /admin/emails: The marketing hub containing a large text area for pasting raw HTML code to broadcast custom email campaigns.

GET /admin/settings/whatsapp: The configuration page to paste and save the Suhail MD Base64 session string to connect the WebSocket.

D. System & Utility Pages

404 Not Found: A friendly, branded error page directing lost users back to the homepage to continue shopping.

500 Internal Server Error: A clean fallback page apologizing for technical difficulties, preventing raw code from leaking to the user if the server crashes.


14. THE HOMEPAGE ANATOMY & AUTHENTICATION UI
A. The Homepage (/) Structure (Top to Bottom)
Because this is the first screen 100% of your users will see, it must be optimized for speed, clarity, and immediate purchasing.

The Global Header (Sticky):

Desktop: Logo on the far left. A wide, prominent search bar in the center. On the right: Account Icon (links to /account or /login) and the Cart Icon (with a dynamic red notification badge showing the number of items).

Mobile: Hamburger menu icon on the left, Logo in the center, Cart Icon on the right. Search bar moves below the header.

The Hero Section (Top Fold):

A clean, high-contrast banner area (using the Off-White/Light Gray background, no distracting photos).

Typography: A bold, dark Slate (#1E293B) headline: "Fresh Produce, Delivered Fast."

Call to Action (CTA): A prominent Forest Green (#166534) "Shop Now" button that smooth-scrolls the user down to the product grid.

The Category Navigation (Horizontal Scroll/Pills):

Directly below the Hero. A row of clean, clickable pill-shaped buttons: [All], [Vegetables], [Fruits], [Cereals], [Dairy & Eggs], [Spices].

Interaction: Clicking a category dynamically filters the grid below without reloading the page, updating the URL to /category/vegetables via the frontend router.

The Main Product Grid:

A responsive CSS Grid (2 columns on mobile, 4 on desktop).

The Product Card: Solid white background, soft drop shadow (box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1)).

Card Contents: Top section contains the cropped 1:1 Cloudinary image. Below the image: Title, Category tag (small text), Price (e.g., KSH 150), and a Forest Green "Add to Cart" button.

The Footer:

Deep Forest Green background.

Contains essential links: Contact Us, Terms of Service, Need Help (Support Form), and the Admin Login link hidden subtly at the very bottom right.

B. Authentication UI & Micro-Interactions (/login & /register)
These pages must feel highly responsive and premium to build trust before the user enters personal details.

The "Spotlight" Cursor Effect:

The login/registration form sits inside a clean, white central card on the off-white background.

Interaction: A custom JavaScript mousemove event listener tracks the user's cursor across the card. It applies a subtle CSS radial-gradient (a very faint Warm Bronze or Light Green glow) that follows the cursor's exact coordinates across the surface of the card, creating a premium, modern "spotlight" effect.

Show/Hide Password Toggle:

Every password input field has an inline "Eye" SVG icon positioned on the far right of the input box.

Interaction: Clicking the icon toggles the input attribute from type="password" to type="text" and changes the SVG icon to an "Eye-slash" to indicate the state.

Input Focus States:

When a user clicks into any input field (Email, Phone, Password), the border color smoothly transitions (transition: border-color 0.3s ease) to the primary Forest Green, and the label floats slightly upward to prevent blocking the typed text.



15. THE ADMIN BROADCAST & EMAIL MARKETING ENGINE
This module bridges the Admin Dashboard in Service A with the Brevo-powered Mailer Microservice (Service B) to allow the admin to send custom, visually stunning promotional campaigns.

A. The Broadcast UI (/admin/emails)
The interface is designed for power and simplicity, assuming the Admin has already built their HTML template using an external visual builder (like Stripo, Beefree, or a custom code editor).

Recipient Selection (Targeting):

A clean toggle/radio group at the top of the form:

[🔘] Send to All Verified Users (System will automatically query the database).

[⚪️] Send to Specific User(s) (Reveals a text input to type comma-separated emails).

Campaign Metadata:

Subject Line: A required text input field (e.g., "🔥 Weekend Sale: 20% Off All Fresh Fruits!").

The HTML Payload Area:

A massive, monospace-font <textarea> taking up the majority of the screen.

Label: "Paste Raw HTML Template".

Validation: The frontend simply checks that the textarea is not empty. It does not strip tags, allowing full <style> blocks, tables, and inline CSS to pass through perfectly.

The Dispatch Interaction:

Admin clicks the Forest Green "Launch Campaign" button.

Micro-Interaction: The button instantly changes to a disabled state with a spinning loading icon (Processing...). This is critical because gathering 500+ emails from the database and sending the API request takes a few seconds, and we must prevent accidental double-clicks.

B. The Backend Processing (Service A Logic)
When the form is submitted to POST /admin/emails/broadcast:

Database Query: If "All Verified Users" was selected, Mongoose runs: User.find({ isEmailVerified: true }).select('email fullName').

Payload Construction: Service A formats this data into a structured JSON object.

JSON
{
  "apiKey": "YOUR_SHARED_MICROSERVICE_KEY",
  "action": "custom_broadcast",
  "subject": "🔥 Weekend Sale: 20% Off All Fresh Fruits!",
  "recipients": [
    { "email": "customer1@gmail.com", "name": "John Doe" },
    { "email": "customer2@yahoo.com", "name": "Jane Smith" }
  ],
  "rawHtml": "<!DOCTYPE html><html>...[pasted code]...</html>"
}
The Handshake: Service A makes a secure HTTP POST request via Axios to http://localhost:4000/api/send (Service B).

C. The Execution (Service B / Brevo Microservice)
This is where the heavy lifting happens without slowing down your main website.

Authentication: Service B checks the apiKey. If it matches the .env, it proceeds.

Bypass Standard Templates: Because the action is custom_broadcast, Service B skips its internal EJS templates (welcome.ejs, etc.).

Brevo Batch Dispatch: * Service B maps the recipients array into the format required by the Brevo SDK.

It injects the rawHtml directly into the htmlContent parameter.

It fires the batch request to Brevo's SMTP servers.

Confirmation: Service B responds to Service A with 200 OK.

Admin UI Update: Service A receives the success response and triggers a green Toast Notification on the Admin's screen: "✅ Campaign successfully dispatched to 245 users."


Gemini said
You caught a subtle but critical gap. While we mapped out the routes (/admin/products) and the image cropping architecture in Sections 8 and 13, I didn't give you the exact, field-by-field breakdown of what the Admin actually sees and types when they sit down to do data entry.

If we don't define the exact forms, developers tend to build clunky, confusing admin panels. Let's lock down the exact user experience for the person actually running the store.

Here is Section 16, detailing the exact Admin Data Entry Workflows. Add this to your master document.

16. ADMIN DATA ENTRY & MANAGEMENT WORKFLOWS
This section defines the exact form fields, UI mechanics, and database interactions for the Admin when they are actively managing the store's inventory and fulfilling orders.

A. Product Management (Entering & Updating)
The Admin needs a seamless way to add new inventory and adjust existing stock or pricing without touching code.

The "Add New Product" Interface:
When the Admin clicks "➕ Add Product", they are presented with a clean, single-page form inside a white, drop-shadowed card.

Product Title: Text Input (e.g., "Organic Sukuma Wiki").

Category: Dropdown Select menu strictly limited to the Enum values: [Vegetables, Fruits, Cereals, Dairy & Eggs, Spices].

Price (KSH): Number Input. (Frontend validation prevents negative numbers).

Stock Quantity: Number Input.

Description: A large Textarea for the product details.

Image Upload (The Cropper): An input file button. Selecting an image opens the Cropper.js modal, forcing the Admin to crop to a 1:1 square before hitting "Save Crop".

Submission: Clicking "Publish Product" packages these fields and the Base64 image string, POSTs them to the backend, and creates a new document in the Products MongoDB collection.

The "Update/Edit Product" Interface:
In the /admin/products inventory table, the Admin clicks an "✏️ Edit" button next to an item.

The Hydrated Form: The exact same form from above opens, but the fields are pre-filled with the existing MongoDB data.

Stock Adjustments: The Admin can easily change the Stock Quantity from 10 to 50 if a new shipment arrives.

Image Replacement: The current Cloudinary image is displayed. A "Replace Image" button allows them to upload and crop a new one, which will overwrite the old URL in the database.

B. Order Management (Updating & Fulfillment)
The Admin dashboard must make it incredibly fast to verify payments and push tracking updates to the customer.

The "Pending Verification" Workflow:

On the main dashboard, the Admin sees a red alert panel: "Orders Awaiting M-Pesa Verification".

The table shows: Order ID, Customer Name, Total Amount, and the M-Pesa Code/Message the user pasted during checkout.

Action: The Admin checks their phone. If the code matches their M-Pesa SMS, they click a green "Approve & Verify" button.

System Response: The database status changes from "Pending Verification" to "Processing", and the WhatsApp WebSocket instantly fires the confirmation message to the user.

The "Update Tracking" Workflow:
When an order is being packed or shipped, the Admin goes to that specific Order's detail page (/admin/orders/:id).

The Update Form: Below the order details is a dedicated "Add Tracking Update" form.

Tracking Status: A dropdown menu for standardized milestones: [Packed & Ready, Dispatched, Arriving Soon, Delivered].

Custom Note (Optional): A text input field for specific details. (e.g., "Rider John is on the way, his number is 0712XXXXXX").

Submission Action: Clicking "Push Update" does two things simultaneously:

It appends a new object { status: "Dispatched", note: "Rider John...", time: Date.now() } to the trackingTimeline array in MongoDB.

It triggers the WhatsApp engine to send the Interactive Button message to the customer, alerting them to check their tracking link.
