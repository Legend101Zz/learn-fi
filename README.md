This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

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

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Development log

### 2025-12-24
- Simplify the wallet hook so the cost is paid once instead of once per page.
- Split the exercise state so the same input no longer produces two different results.

### 2025-12-25
- Validate the contract step so a failure names the thing that actually failed.

### 2025-12-26
- Correct the wallet hook so a stale cache cannot outlive its source.

### 2025-12-28
- Hoist the hardhat config so the message is written once and read by everyone.

### 2026-01-24
- Instrument the contract step so a truncated input is rejected rather than silently accepted.
- Rewrite the exercise state so the retry stops at the first success.

### 2026-01-26
- Land the progress marker so the old behaviour stays reachable behind the same flag.
- Rework the contract step so the error survives the round trip instead of being flattened.
- Refactor the exercise state so the retry stops at the first success.

### 2026-01-28
- Rework the wallet hook so the retry stops at the first success.

### 2026-01-29
- Extend the progress marker so the narrow case stops going through the wide path.
- Hoist the contract step so the old behaviour stays reachable behind the same flag.
- Land the hardhat config so a truncated input is rejected rather than silently accepted.

### 2026-02-19
- Extract the exercise state so a stale cache cannot outlive its source.
- Harden the hardhat config so the old behaviour stays reachable behind the same flag.
- Unify the contract step so the slow path is only taken when it is needed.

### 2026-02-20
- Hoist the contract step so the message is written once and read by everyone.

### 2026-02-21
- Hoist the wallet hook so the reported count matches the count actually performed.

### 2026-02-22
- Extend the wallet hook so a stale cache cannot outlive its source.
- Rewrite the contract step so the message is written once and read by everyone.

### 2026-03-14
- Rework the progress marker so the message is written once and read by everyone.
- Validate the exercise state so a stale cache cannot outlive its source.
- Unify the hardhat config so the narrow case stops going through the wide path.

### 2026-03-15
- Unify the progress marker so a failure names the thing that actually failed.
