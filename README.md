# 🍵 GetMeAChai - Patreon Clone

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=GetMeAChai&fontSize=90&animation=fadeIn&fontAlignY=38" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.0-38B2AC?style=for-the-badge&logo=tailwind-css" />
  <img src="https://img.shields.io/badge/MongoDB-Checked-47A248?style=for-the-badge&logo=mongodb" />
  <img src="https://img.shields.io/badge/Razorpay-Integrated-020425?style=for-the-badge&logo=razorpay" />
</p>

---

### 🚀 Overview
A high-performance **Full-Stack Crowdfunding Platform** built with Next.js 14. This platform empowers creators to receive financial support from their community through a seamless "Chai" donation system.

### ✨ Key Features
- **⚡ Next.js 14 App Router** – Leveraging Server Actions for secure, lightning-fast data handling.
- **🛡️ Secure Auth** – Seamless social login via GitHub powered by **NextAuth.js**.
- **💳 Razorpay Integration** – Secure, real-time payment processing for a smooth user experience.
- **🏆 Dynamic Leaderboards** – Real-time updates showcasing top supporters and messages.
- **📱 Fully Responsive** – Elegant, mobile-first UI crafted with Tailwind CSS.

---

### 🛠️ Tech Stack
| Frontend | Backend | Database | Payments |
| :--- | :--- | :--- | :--- |
| Next.js 14 | Next.js Server Actions | MongoDB (Mongoose) | Razorpay |

---

### 📂 Project Structure
```text
├── app/              # Next.js App Router (Pages & API)
├── components/       # Reusable UI components
├── models/           # Mongoose schemas (User, Payment)
├── actions/          # Server Actions for DB operations
├── public/           # Static assets (GIFs, Icons)
└── db/               # Database connection logic
```
## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1️⃣ Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/get-me-a-chai.git
cd get-me-a-chai
```

### 2️⃣ Install dependencies

```bash
npm install
```

### 3️⃣ Environment Variables

Create a `.env.local` file in the root directory and add the following credentials:

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret
GITHUB_ID=your_github_oauth_id
GITHUB_SECRET=your_github_oauth_secret
MONGODB_URI=your_mongodb_connection_string
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

### 4️⃣ Run the development server

```bash
npm run dev
```

Open **http://localhost:3000** in your browser to view the app 🚀

---

<p align="center">
<b>Developed with ❤️ by Manish</b><br><br>
<i>Building the future of creator support, one chai at a time.</i>
</p>
