# Nominafix LATAM

A modern payroll management system for Latin American businesses built with Next.js 14 and TypeScript.

## Features

- ✅ **Vercel Web Analytics** - Integrated analytics to track visitors and page views
- 🚀 **Next.js 14** - Using the latest App Router for optimal performance
- 📊 **TypeScript** - Type-safe codebase
- 🎨 **Modern UI** - Responsive design with Tailwind CSS
- 🌍 **LATAM Focus** - Tailored for Latin American payroll requirements

## Vercel Web Analytics

This project includes Vercel Web Analytics integration as described in the official Vercel documentation. The `Analytics` component is added to the root layout (`app/layout.tsx`), enabling automatic tracking of:

- Page views
- User sessions
- Performance metrics
- Route changes (with Next.js App Router support)

### How it works

The `@vercel/analytics` package is installed and the `<Analytics />` component is imported from `@vercel/analytics/next` in the root layout. This provides seamless integration with Next.js, including automatic route detection.

```tsx
import { Analytics } from '@vercel/analytics/next'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}
```

### Enabling Analytics

To enable analytics for your deployment:

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click the **Analytics** tab
4. Click **Enable** from the dialog

After deployment, analytics data will be available in the Vercel dashboard.

## Getting Started

### Prerequisites

- Node.js 18.x or later
- npm, yarn, pnpm, or bun

### Installation

```bash
# Install dependencies
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

### Development

Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Building for Production

```bash
npm run build
npm run start
```

### Linting

```bash
npm run lint
```

## Deployment

### Deploy to Vercel

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

```bash
vercel deploy
```

Or connect your Git repository to Vercel for automatic deployments on every push to main.

### Verifying Analytics

After deployment, verify analytics is working:

1. Visit your deployed site
2. Open browser DevTools > Network tab
3. Look for a Fetch/XHR request to `/_vercel/insights/view`
4. Check your Vercel Dashboard > Project > Analytics tab for data

## Project Structure

```
nominafix-latam/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout with Analytics
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── public/                # Static assets
├── next.config.js         # Next.js configuration
├── tsconfig.json          # TypeScript configuration
└── package.json           # Dependencies
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Analytics Documentation](https://vercel.com/docs/analytics)
- [Vercel Analytics Package](https://vercel.com/docs/analytics/package)
- [Analytics Custom Events](https://vercel.com/docs/analytics/custom-events)
- [Analytics Privacy & Compliance](https://vercel.com/docs/analytics/privacy-policy)

## License

This project is private and proprietary.
