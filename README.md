[README.md](https://github.com/user-attachments/files/25309188/README.md)
# Nyota Loan - Fast Mobile Loans Web App

A modern, responsive loan application platform built for Kenyan users with Next.js 14, React, Tailwind CSS, and Framer Motion.

## Features

- 🌟 **Modern Dark UI** - Soft dark background with teal-green gradients
- 📱 **Mobile-First Design** - Optimized for mobile devices
- ⚡ **Fast & Smooth** - Page transitions and animations with Framer Motion
- 🔔 **Live Notifications** - Real-time loan approval popups
- ✅ **Payment Validation** - Smart M-PESA message verification
- 🎨 **shadcn/ui Components** - Beautiful, accessible UI components

## Tech Stack

- **Framework**: Next.js 14+ (App Router)
- **UI Library**: React 18
- **Styling**: Tailwind CSS
- **Components**: shadcn/ui
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Notifications**: Sonner (toast)
- **Language**: TypeScript

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Clone or extract the project:
```bash
cd nyota-loan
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

## Project Structure

```
nyota-loan/
├── app/
│   ├── apply/                 # Application form page
│   ├── eligibility-results/   # Loan selection page
│   ├── payment-instructions/  # M-PESA payment guide
│   ├── validate-payment/      # Payment verification
│   ├── success/              # Success confirmation
│   ├── layout.tsx            # Root layout
│   ├── page.tsx              # Landing page
│   └── globals.css           # Global styles
├── components/
│   ├── ui/                   # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   ├── dialog.tsx
│   │   ├── textarea.tsx
│   │   └── sonner.tsx
│   └── logo.tsx              # Logo component
├── lib/
│   └── utils.ts              # Utility functions
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── next.config.js
```

## Pages & Flow

1. **Landing Page** (`/`)
   - Hero section with loan benefits
   - "Apply Now" CTA button

2. **Application Form** (`/apply`)
   - Name, phone, ID number, loan type
   - Eligibility check

3. **Eligibility Results** (`/eligibility-results`)
   - Live loan approval notifications
   - Loan amount selection (KSh 5,500 - 60,600)
   - Processing fees display

4. **Payment Instructions** (`/payment-instructions`)
   - Step-by-step M-PESA guide
   - Till number: 3115087
   - Business name: BLUEFLOW SOLUTIONS

5. **Validate Payment** (`/validate-payment`)
   - M-PESA message verification
   - Real-time validation feedback

6. **Success Page** (`/success`)
   - Confirmation with confetti animation
   - Next steps information

## Loan Options

| Amount (KSh) | Fee (KSh) |
|-------------|-----------|
| 5,500       | 100       |
| 6,800       | 130       |
| 7,800       | 170       |
| 9,800       | 190       |
| 11,200      | 230       |
| 16,800      | 250       |
| 21,200      | 270       |
| 25,600      | 400       |
| 30,000      | 470       |
| 35,400      | 590       |
| 39,800      | 730       |
| 44,200      | 1,010     |
| 48,600      | 1,600     |
| 60,600      | 2,050     |

*Interest rate: 10% over 2-month term*

## Deployment

### Deploy to Vercel (Recommended)

1. Push your code to GitHub

2. Import project on [Vercel](https://vercel.com):
   - Connect your GitHub repository
   - Vercel will auto-detect Next.js
   - Click "Deploy"

3. Your app will be live at `https://your-app.vercel.app`

### Build for Production

```bash
npm run build
npm start
```

## Customization

### Colors

Edit `app/globals.css` to change the color scheme:

```css
:root {
  --background: 215 28% 7%;      /* Dark background */
  --primary: 199 89% 48%;        /* Teal */
  --secondary: 160 84% 39%;      /* Green */
  --accent: 24 95% 53%;          /* Orange */
}
```

### Loan Amounts & Fees

Edit `app/eligibility-results/page.tsx`:

```typescript
const loanOptions = [
  { amount: 5500, fee: 100 },
  // Add more options...
]
```

### Payment Details

Edit `app/payment-instructions/page.tsx`:

```typescript
const tillNumber = "3115087"
const businessName = "BLUEFLOW SOLUTIONS"
```

## Features Highlights

- ✅ **No localStorage** - Uses sessionStorage for temporary data
- ✅ **Responsive Grid** - Auto-adjusts loan cards per screen size
- ✅ **Live Notifications** - Random loan approvals every 1-3 seconds
- ✅ **Smart Validation** - Real-time M-PESA message verification
- ✅ **Smooth Animations** - Framer Motion page transitions
- ✅ **Dark Mode** - Beautiful dark theme by default
- ✅ **Mobile Optimized** - Touch-friendly, mobile-first design

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This project is provided as-is for educational and commercial use.

## Support

For issues or questions, please check the documentation or contact support.

---

Built with ❤️ for Kenyan loan applicants
