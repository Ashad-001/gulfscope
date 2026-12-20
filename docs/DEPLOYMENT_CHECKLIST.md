# GulfScope deployment checklist

Use the existing linked Vercel project if available. Keep the repository root, Next.js preset, Node.js 22.x, and `npm run build`; no application environment variables are required. Deploy the exact release commit as a preview before publishing to the existing production domain. Keep the current production deployment available for rollback.

On the public domain, check the homepage, atlas links, Field Desk with POWER, IMERG and SMAP, and the native Bahrain month selector. Verify the six `/api/studies/<site>` responses and test the site from a signed-out mobile browser. OpenStreetMap tiles provide map context; the site index and coordinate fallback remain usable without tiles.
