HAGGLEAI / NEXORA - VERCEL FRONTEND PACKAGE
===========================================

FILES
-----
index.html       Homepage
shop.html        Shopping catalogue
vercel.json      Minimal Vercel static-site configuration

DEPLOY TO VERCEL
----------------
1. Extract this ZIP file.
2. Open Vercel and choose Add New -> Project.
3. Import your GitHub repository, or upload/deploy this folder using your preferred Vercel workflow.
4. Set the project Root Directory to the folder containing index.html, shop.html and vercel.json.
5. Framework Preset: Other.
6. Build Command: leave empty.
7. Output Directory: leave empty (or use ./ if the UI requires a value).
8. Deploy. Vercel will serve index.html at / and shop.html at /shop.html.

PRODUCT PHOTOS
--------------
- The shop now automatically searches Wikimedia Commons when a shopper opens a product subcategory.
- Search results are cached in that browser to reduce repeat requests.
- If image search is unavailable or a photo fails, the existing built-in product illustration is shown instead.
- Hover over a product photo to see available source/author/licence information where supplied by Wikimedia.
- Photos are matched to the product TYPE/subcategory search phrase, not guaranteed exact brand/model photos. This catalogue generates placeholder brand/model names; exact SKU-level matching needs a real product list with actual brand/model identifiers.
- The homepage photo wall also loads real category-related images from Wikimedia Commons. Internet access is required for remote photos.

IMPORTANT BACKEND LIMITATION
---------------------------
This package contains only the two HTML files you supplied. It does NOT contain your FastAPI backend, database, admin dashboard, payment integration, or API deployment configuration.

The shop's API base is selected in this order:
1. window.HAGGLE_API, if defined before the shop script runs;
2. localStorage key "haggle_api";
3. http://localhost:8000/api when testing on localhost;
4. same-origin /api on the deployed site.

Therefore, Vercel can host the frontend, but login/registration, server-side orders, admin features and live negotiations will only work after the matching backend is deployed and the API base points to it. The frontend's offline/demo fallback is not a substitute for a live backend. Do not enter payment credentials or treat demo negotiation prices as binding.

No API keys or .env files are included in this package.
