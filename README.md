# lsg-bank

LSG Bank is a demo personal banking web app, built to show off design editing with [Hexby](https://hexby.ai).

All names, accounts and figures are made-up sample data.

## Pages

| Route | What's on it |
|---|---|
| `/` | Balances, quick actions, net worth, spending and recent activity |
| `/accounts` | Account tiles, balance history, details and documents |
| `/transactions` | Searchable, filterable transaction table and spending breakdown |
| `/cards` | Card wallet, spending limits, card controls and rewards |
| `/payments` | Send money, scheduled payments and loans |
| `/investments` | Performance, holdings, savings goals and budgets |

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router)
- React 19 and TypeScript
- Plain CSS with variables, in `app/globals.css`

## Getting started

You need Node.js 20.9 or later.

```bash
npm install
```

```bash
npm run dev
```

Then open http://localhost:3000.

For a production build, run `npm run build` and then `npm start`.

## Project structure

```
app/          Pages and global styles
components/   UI components
lib/data.ts   Sample data
```

## Using it with Hexby

Open this folder in [Hexby](https://hexby.ai) to edit the design visually. Most page sections are their own components with default sample data, so they can be rendered one at a time, for example `AccountCard`, `TransactionsTable`, `SendMoneyForm` and `HoldingsTable`.
