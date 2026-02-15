# RadioAI Proxy with Vercel Speed Insights

A serverless proxy API for RadioAI with integrated Vercel Speed Insights for real-time performance monitoring.

## Features

- ✅ **Vercel Speed Insights** - Real-time performance monitoring
- 🚀 **Serverless API** - Scalable proxy endpoint
- 📊 **Core Web Vitals Tracking** - Monitor LCP, FID, CLS, TTFB, and FCP
- 🔐 **CORS Enabled** - Cross-origin resource sharing configured

## Speed Insights Setup

This project includes Vercel Speed Insights configured and ready to track performance metrics.

### What's Configured

1. **Package Installation**: The `@vercel/speed-insights` package is included in `package.json`
2. **Script Integration**: The Speed Insights script is integrated in `public/index.html`
3. **Automatic Tracking**: Performance metrics are automatically collected from real user visits

### Viewing Performance Data

1. Deploy your app to Vercel:
   ```bash
   vercel deploy
   ```

2. Access the Speed Insights dashboard:
   - Go to your [Vercel Dashboard](https://vercel.com/dashboard)
   - Select your project
   - Click the **Speed Insights** tab
   - View real-time performance metrics

### Metrics Tracked

- **LCP** (Largest Contentful Paint) - Loading performance
- **FID** (First Input Delay) - Interactivity
- **CLS** (Cumulative Layout Shift) - Visual stability
- **TTFB** (Time to First Byte) - Server responsiveness
- **FCP** (First Contentful Paint) - Perceived load speed

## API Endpoint

### POST /api/proxy

Proxy endpoint for RadioAI API requests with CORS support.

**Request Body:**
```json
{
  "idpage": "your-project-id",
  "token": "your-auth-token",
  "endpoint": "chat",
  "requestBody": {}
}
```

**Parameters:**
- `idpage` (required) - Project ID
- `token` (required) - Authorization token
- `endpoint` (optional) - API endpoint ('chat' or 'presence')
- `requestBody` (optional) - Request payload

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": {}
}
```

## Development

Install dependencies:
```bash
npm install
```

Run locally:
```bash
npm run dev
```

## Deployment

Deploy to Vercel:
```bash
vercel deploy
```

Or connect your GitHub repository to Vercel for automatic deployments.

## Speed Insights Notes

- The Speed Insights script is loaded from `/_vercel/speed-insights/script.js`
- This route is automatically added by Vercel after deployment
- Data collection begins immediately after deployment
- View metrics after a few days of visitor traffic

## Privacy & Compliance

Vercel Speed Insights is compliant with:
- GDPR
- CCPA
- Other privacy regulations

Learn more: [Vercel Speed Insights Privacy Policy](https://vercel.com/docs/speed-insights/privacy-policy)

## License

MIT
