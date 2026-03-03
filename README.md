# NominaFix LATAM

A modern payroll management system for Latin America, built with Next.js and integrated with Vercel Web Analytics.

## Features

- **Modern Stack**: Built with Next.js 15, React 19, and TypeScript
- **Analytics Ready**: Integrated with Vercel Web Analytics for tracking user interactions and page views
- **Responsive Design**: Optimized for all devices
- **Type-Safe**: Full TypeScript support for better developer experience

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, pnpm, or bun package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd nominafix-latam
```

2. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

3. Run the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

4. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Web Analytics

This project is configured with Vercel Web Analytics to track:
- Page views
- User interactions
- Performance metrics
- Custom events (can be added as needed)

### How it works

The `@vercel/analytics` package has been installed and the `<Analytics />` component is integrated in the root layout (`app/layout.tsx`). This automatically tracks page views and navigation events.

To view analytics data:
1. Deploy your app to Vercel
2. Go to your Vercel dashboard
3. Select your project
4. Click the **Analytics** tab
5. Enable Web Analytics if not already enabled

Once deployed and users visit your site, you'll see a Fetch/XHR request in your browser's Network tab from `/_vercel/insights/view`.

### Adding Custom Events

You can track custom events by importing the `track` function:

```tsx
import { track } from '@vercel/analytics';

// Track a custom event
track('button_clicked', { button_name: 'submit' });
```

## Project Structure

```
nominafix-latam/
├── app/                  # Next.js App Router
│   ├── layout.tsx       # Root layout with Analytics
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles
├── public/              # Static assets
├── .eslintrc.json       # ESLint configuration
├── next.config.ts       # Next.js configuration
├── tsconfig.json        # TypeScript configuration
└── package.json         # Dependencies and scripts
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Deployment

### Deploy to Vercel

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel deploy
```

Or connect your Git repository to Vercel for automatic deployments on every push.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Analytics Documentation](https://vercel.com/docs/analytics)
- [React Documentation](https://react.dev)

## License

This project is private and proprietary.
