<div align="center">

# 🌾 AgroVision - Smart Farming Platform

### *AI-assisted tools for Indian farmers in one web app*

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

[🚀 Live Demo](https://agrovisioncm.vercel.app) • [🌱 Plant Identifier](https://chatagrovision.vercel.app/) • [🐛 Report Bug](https://github.com/SHASHWAT0202/agrovision-growsmart-main/issues)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🤖 **AgriBot AI Assistant**
- Farming chatbot page (`/agrobot.html`) backed by a hosted AgriBot API
- Answers crop, soil, pest and weather questions in plain language

</td>
<td width="50%">

### 🌱 **Soil & Crop Recommendations**
- Links to the Smart Soil AI analyser, which recommends crops for a location

</td>
</tr>
<tr>
<td width="50%">

### 📸 **Plant Identification**
- Opens the AgroVision plant identifier (image-based plant recognition)

</td>
<td width="50%">

### 📅 **Farmer's Calendar**
- Region-based (North / South / East / West India) monthly crop schedules
- Crop details, seasonal tips and weather advisories from a curated dataset

</td>
</tr>
<tr>
<td width="50%">

### 🗺️ **Farm Map**
- Google Maps with satellite view and "find me" geolocation
- Example field/sensor markers showing how soil readings would be displayed

</td>
<td width="50%">

### 🛒 **Agri Marketplace**
- Seeds, fertilisers and equipment catalogue with a cart
- Razorpay checkout (test mode)

</td>
</tr>
<tr>
<td width="50%">

### 🌤️ **Weather Panel**
- 7-day forecast UI based on the user's location
- Currently uses generated sample data; the backend weather endpoint is stubbed in `src/config/api.ts`

</td>
<td width="50%">

### 🌓 **Polished UI**
- Responsive layout, light/dark theme, Framer Motion animations, shadcn/ui components

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

| Area | Tools |
|------|-------|
| Frontend | React 19, TypeScript, Vite 8 |
| UI | Tailwind CSS, shadcn/ui (Radix UI), Lucide icons, Framer Motion |
| Maps | Google Maps JavaScript API |
| Payments | Razorpay Checkout |
| AI services | AgriBot chat API, Smart Soil AI analyser, plant identifier (separate deployments) |
| Hosting | Vercel |

---

## 🚀 Quick Start

### Prerequisites
- Node.js 20.19+ (or 22.12+) and npm

### Installation

```bash
git clone https://github.com/SHASHWAT0202/agrovision-growsmart-main.git
cd agrovision-growsmart-main
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:8080
```

### Environment variables

| Variable | Used for |
|----------|----------|
| `VITE_GOOGLE_MAPS_API_KEY` | Farm map (Maps JavaScript API). Restrict the key to your domains. |
| `VITE_RAZORPAY_KEY_ID` | Marketplace checkout (key id only; the key secret never goes in the frontend) |
| `VITE_API_BASE_URL` | Optional: base URL of the AgroVision backend |

### Build for production

```bash
npm run build
npm run preview
```

---

## 📁 Project Structure

```
agrovision-growsmart-main/
├── public/
│   └── agrobot.html          # AgriBot chat page
├── src/
│   ├── components/           # Feature sections (WeatherForecast, RealGoogleMaps, ShopSection,
│   │                         #   SoilCropSection, PlantClassification, FarmerCalendar, AIChat, ...)
│   │   └── ui/               # shadcn/ui components
│   ├── config/api.ts         # API endpoints and env-driven keys
│   ├── data/                 # Farmer's calendar dataset
│   ├── hooks/                # useRazorpay, toast, mobile helpers
│   └── pages/                # Index and NotFound
└── vite.config.ts
```

---

## 🔗 Related services

AgroVision's AI features run as separate services:

- **AgriBot**: farming chatbot API used by `public/agrobot.html`
- **Smart Soil AI analyser**: location-based crop recommendations
- **Plant identifier**: image-based plant recognition

---

<div align="center">

### 🌾 Built with ❤️ for sustainable farming

**Built by [Shashwat Ranjan](https://github.com/SHASHWAT0202)**

</div>
