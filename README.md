<div align="center">
  <img src="AUMLogo.jpg" alt="Atharva University Logo" width="120" />
  <h1>UniStudentPortal — Student Attendance & Smart QR Check-In</h1>
  <p><strong>Atharva University, Mumbai</strong></p>
  <p>A real-time, anti-proxy student attendance portal featuring single-device hardware locking, last-bench QR scanning, and 85% eligibility tracking powered by Firebase Firestore.</p>

  <p>
    <a href="https://unistudentportal.onrender.com" target="_blank">
      <img src="https://img.shields.io/badge/🚀_Live_Demo-Open_Website-4F46E5?style=for-the-badge" alt="Live Demo" />
    </a>
  </p>

  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![Firebase](https://img.shields.io/badge/Firebase_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
</div>

---

## 🌐 Live Demo

Try out the deployed student portal directly in your browser:

👉 **[Open UniStudentPortal Live Demo](https://unistudentportal.onrender.com)**

*(Replace `https://YOUR-LIVE-DEMO-URL.com` with your actual GitHub Pages / Firebase Hosting / Vercel / Netlify URL.)*

---

## 📌 Overview

**UniStudentPortal** is a lightweight, mobile-first, zero-build web application designed for students at **Atharva University**. Synced in real time via **Firebase Firestore**, it lets students scan live classroom QR projections securely from their phones, track subject-wise attendance against the 85% requirement, inspect multi-lecture calendars, and submit Leave/OD applications with attachments.

---

## ✨ Key Features

- **Single-Device Security Lock**:
  - Binds a student's Roll No/PRN to a unique hardware ID (`deviceLocks` collection) to prevent proxy logins from shared devices.
  - Includes a built-in **Request Device Reset** workflow (accessible both pre-login and post-login) routed directly to the student's assigned Class Teacher.
- **Optimized Mobile QR Scanner**:
  - Powered by `html5-qrcode` with native hardware `BarcodeDetector` support, continuous autofocus, exposure compensation for bright projector screens, and a manual **Refocus** button.
  - **Last-Bench Zoom Controls**: Slider and preset buttons (`1× Front`, `2× Mid`, `3× Back`) for scanning classroom QR codes from afar.
- **Weighted Slot Tracking & 85% Target Calculator**:
  - Automatically credits multi-hour lab slots based on session duration (`slotWeight`).
  - Live **85% Eligibility Warning Banner** that calculates the exact number of consecutive lectures needed to reach the university threshold.
- **Real-Time Analytics & Pie Chart**:
  - Solid attendance breakdown pie chart powered by **Chart.js** showing Present, Late, and Absent slot ratios.
  - **Subject-Wise Attendance Scores**: Individual subject progress cards displaying `P / L / A` counts, percentages, and color-coded status bars.
- **History List & Multi-Lecture Calendar**:
  - Toggle between a filterable **Daily List** and an interactive color-coded **Multi-Lecture Calendar** with a slide-down daily lecture drawer.
- **Leave / On-Duty (OD) Applications**:
  - Submit, edit, or withdraw Medical, NSS/Sports/Cultural OD, Hackathon/Project OD, or Casual leave requests.
  - Supports uploading medical certificates or supporting documents (images/PDF up to **3MB**).
- **Faculty Directory & CSV Export**:
  - Searchable directory that decodes short faculty codes into full names and subjects taught.
  - One-click **Export Attendance CSV** to download personal attendance history.
- **Adaptive & Responsive UI**:
  - Built-in Dark and Light mode toggle.
  - Focused slide-out sidebar drawer on mobile viewports (`< 768px`) alongside a full multi-card dashboard on desktop.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN) |
| **Icons & Typography** | Lucide Icons, Google Fonts (`Inter`) |
| **QR Scanning** | `html5-qrcode` (with native `BarcodeDetector` support) |
| **Data Visualization** | `Chart.js` (v4.4.1) |
| **Backend & Database** | Firebase v10 Compat SDK (Authentication & Cloud Firestore) |
| **Security** | Google reCAPTCHA Enterprise, Device Hardware Binding, Token-Verified QR Check-Ins |

---

## 📂 Project Structure

```text
├── AUMLogo.jpg              # Atharva University official emblem
├── UniStudentPortal.html    # Student Check-In Portal & Analytics
└── README.md                # Project documentation
