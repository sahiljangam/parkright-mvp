# ParkRight - Parking Discovery MVP

**Know before you park. No more towing anxiety.**

## Overview

ParkRight is a parking discovery and guidance product for Indian cities. It helps users find nearby parking options and understand their legitimacy, risk, and enforcement before parking.

## Features

- 🔍 **Smart Search** - Find parking near any landmark
- 🟢 **Risk Classification** - Clear indicators for safe, risky, and illegal parking
- 📊 **Legitimacy Info** - Understand if parking is allowed, tolerated, or illegal
- ⏰ **Time-based Guidance** - Know when parking is safe or risky
- 💰 **Price Transparency** - See paid vs. free parking options
- ✅ **Civic Responsibility** - Encourages legal parking with safer alternatives

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Deployment:** Vercel

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd parkright
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Deployment to Vercel

### Option 1: Deploy from GitHub (Recommended)

1. Push your code to GitHub:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-github-repo-url>
git push -u origin main
```

2. Go to [vercel.com](https://vercel.com)
3. Click "Import Project"
4. Select your GitHub repository
5. Vercel will auto-detect Next.js and deploy
6. Your app will be live at `https://parkright.vercel.app` (or your custom domain)

### Option 2: Deploy with Vercel CLI

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts to deploy

## Project Structure

```
parkright/
├── app/
│   ├── api/parking/         # API route for parking search
│   ├── components/          # React components
│   │   ├── SearchPage.tsx   # Home/search screen
│   │   ├── ParkingList.tsx  # List of parking options
│   │   └── ParkingDetail.tsx # Detail view
│   ├── data.ts              # Sample parking data
│   ├── types.ts             # TypeScript types
│   ├── globals.css          # Global styles
│   ├── layout.tsx           # Root layout
│   └── page.tsx             # Main page component
├── public/                  # Static assets
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

## Current Coverage

**City:** Pune  
**Areas:** FC Road, Deccan Gymkhana, Fergusson College  
**Parking Locations:** 6 sample locations

## Roadmap

### Phase 1: MVP (Current)
- ✅ Search and discovery
- ✅ Risk classification
- ✅ Detail views
- ✅ User feedback

### Phase 2: Validation
- [ ] Expand to 50+ parking locations
- [ ] Auto-location detection
- [ ] Photo evidence
- [ ] Popular searches

### Phase 3: Scale
- [ ] Multiple cities
- [ ] User-submitted parking
- [ ] Real-time updates
- [ ] Premium features

## Contributing

This is currently a prototype/MVP. For any issues or suggestions, please contact the team.

## License

Proprietary - All rights reserved
