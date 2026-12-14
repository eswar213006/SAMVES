# SAMVES portfolio

A responsive, cinematic React + Vite portfolio. It is a static client-side site: there is no database, backend, authentication, or admin upload feature. Public GitHub repository metadata is read from GitHub's unauthenticated API; no token is included in the frontend.

## Run and deploy

```sh
npm install
npm run dev
npm run build
```

Deploy the generated `dist/` folder with Vercel. The included `vercel.json` sends client-side routes to `index.html`.

## Add your own content

All editable content is in `src/data/`. Empty arrays and strings are intentional; add only details, metrics, and links you can verify.

- **Hero copy and media:** `summaries.js` contains minimal non-biographical copy. In `heroConfig.media`, set `type` to `"image"` or `"video"` and `src` to a file in `public/`. Leave `src` empty to keep the abstract artwork. Videos are muted and inline.
- **About, portrait, and contact:** `contact.js` contains empty bio, interests, and contact fields. Add a verified email/profile URL as needed. Set `mediaSlot.src` to a real image or silent video; the abstract panel remains until an asset is configured.
- **Profiles:** `profiles.js` keeps the four profile choices. Their selection and Continue flow work without project data.
- **Projects and categories:** `projects.js` supports unlimited categories and manually supplied project records. Add a category `id`, `name`, and `assignedRoles`; add project records with `categoryId`, `title`, `description`, `technologies`, optional `githubUrl`/`demoUrl`, and a supported `status`. Leave unavailable fields empty. The page also loads the configured account's latest public repositories directly from GitHub and provides refresh, loading, error, and empty states. Change `githubConfig.username` to the intended public account; only public metadata is requested, and GitHub rate limits can temporarily prevent refresh.
- **Coding Journey:** `codingJourney.js` holds the LeetCode, GeeksforGeeks, CodeChef, and HackerRank profile links. Statistics are not fetched because the app has no configured reliable source. Add only verified metrics with a source and `lastUpdated`; unsupported live values are not shown.
- **Resumes:** `resumes.js` starts empty. Add a record only after its PDF exists, set `filePath` to `/resumes/name.pdf`, and place the file in `public/resumes/`. A configured Google Drive PDF URL is also supported.
- **Certifications:** `certifications.js` starts empty. Add verifiable records and credential links; optional badges are kept in the same file.

There are no upload forms: adding content means editing these data files and deploying the static site. The profile editor changes display names and themes for the current browser session only.

## Accessibility and appearance

The interface supports keyboard focus, touch input, responsive layouts, and `prefers-reduced-motion`. Abstract artwork is CSS-generated and contains no person or portrait placeholder.
