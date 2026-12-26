# MyPortfolio

**Track and analyze Korean and US stocks, ETFs, and cash in one dashboard.** Available in Korean and English.

👉 [myportfolio.blueming.net](https://myportfolio.blueming.net)

## Features

- **Assets**: holdings by account, bank balances, goals, living expenses, and an investment diary
- **Stock research**: screener, CAN SLIM, ten-bagger search, and chart pattern similarity
- **Market data**: the Korean market, ETF flows, earnings, and analyst reports
- **Strategy tests**: backtesting, threshold trading, portfolio mix, and position sizing
- **AI**: daily briefings on your holdings, and insights
- **Alerts**: price alerts and web push notifications

The Kiwoom Securities connection is experimental and turned off.

## Run it

You need Node.js 20.9 or later and a [Neon](https://neon.tech) PostgreSQL database.

1. Run `schema.sql` on your database.
2. Copy `.env.example` to `.env.local` and fill it in. `DATABASE_URL`, `SESSION_SECRET`, and `ENCRYPTION_KEY` are required.
3. For AI features, add `OPENAI_API_KEY`. For Korean market data, add `DART_API_KEY`, `KRX_API_KEY`, and `DATA_GO_KR_KEY`.
4. Start the app:

   ```bash
   npm install
   npm run dev
   ```

Open `http://localhost:3001`.

> Don't change `ENCRYPTION_KEY` once you've started using it. If you lose it, encrypted data can't be recovered.

## Built with

Next.js 16 · React 19 · Neon PostgreSQL · Recharts · next-intl · Vercel Cron

For information only. This is not investment advice.
