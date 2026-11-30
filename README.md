## Environment Variables

This project is deployed on Vercel, and all environment variables are configured
in the Vercel dashboard (Project → Settings → Environment Variables).
No `.env` file is committed to this repo.

To run the project locally, pull them with the Vercel CLI:

    vercel link
    vercel env pull .env

Or create a `.env` file yourself using the names below and your own values.

### Payments (PayHero, M-Pesa / Airtel)

| Variable | Description |
|---|---|
| `PAYHERO_CHANNEL_ID` | PayHero payment channel ID |
| `PAYHERO_API_USERNAME` | PayHero API username |
| `PAYHERO_API_PASSWORD` | PayHero API password |
| `PAYHERO_WEBHOOK_KEY` | Key used to verify PayHero webhooks |
| `USD_TO_KES` | USD to KES exchange rate used for conversions |

### Payments (Paystack, cards)

| Variable | Description |
|---|---|
| `PAYSTACK_SECRET_KEY` | Paystack secret key (server-side only) |
| `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY` | Paystack public key |

### Firebase

| Variable | Description |
|---|---|
| `FIREBASE_SERVICE_ACCOUNT` | Firebase Admin service account JSON (server-side only) |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Firebase web API key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Firebase auth domain |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Firebase project ID |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Firebase app ID |
| `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID` | Firebase analytics measurement ID |

### Email

| Variable | Description |
|---|---|
| `BREVO_API_KEY` | Brevo API key for sending emails |
