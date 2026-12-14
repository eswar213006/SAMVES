# SAMVES portfolio

Static React + Vite portfolio with separate Software Development and Cybersecurity journeys. There is no database, backend, authentication, upload service, or client-side API token. All personal configuration is intentionally empty until you supply verified details.

## Run and deploy

```sh
npm install
npm run dev
npm run build
```

Deploy `dist/` to Vercel. `vercel.json` directs client-side routes to `index.html`.

## Profiles and navigation

The profile chooser keeps Software Development, Cybersecurity, Projects, and All Access. Software Development shows Coding Journey; Cybersecurity shows Security Journey. Projects and All Access show both distinct journeys. Direct-entry profile query parameters remain available, for example `/?profile=security`.

## Configure public GitHub repositories

Edit `src/data/github.js`:

- Set `githubConfig.username` to the public GitHub username. The site uses GitHub's unauthenticated public repositories endpoint; never add a token.
- In `repositoryRoleAssignments`, add exact `owner/repository` keys and assign `"software-development"`, `"cybersecurity"`, or `"shared"`. The app never guesses a role from a repository name or topics.
- In `repositoryOverrides`, optionally set `featured`, `demoUrl`, or a `languages` array for an exact `owner/repository`.

Software Development shows Software Development and Shared assignments. Cybersecurity shows Cybersecurity and Shared assignments. Projects and All Access show every configured category plus unassigned public repositories in a separate neutral group. GitHub descriptions, primary language, topics, repository URLs, and update times come from public repository metadata. Refresh, loading, rate-limit/error, and empty states are included.

## Configure profile cards and content

Edit the matching file under `src/data/`:

- `codingJourney.js`: LeetCode, GeeksforGeeks, CodeChef, and HackerRank username, profile URL, metric label/value, and description.
- `securityPlatforms.js`: TryHackMe, Hack The Box, PortSwigger Web Security Academy, and picoCTF username, profile URL, metric label/value, and description.
- Platform cards use the same component. Metrics are manual only—set `metricValue`, and optionally `metricSource` and `metricUpdatedAt`; an unset value displays `—`. Profile links remain non-clickable until a URL is configured.
- `projects.js`: categories and project records with `id`, `title`, `categoryId`, `assignedRoles`, description, technologies, GitHub/live-demo URLs, and optional `image` or `screenshots` paths. Use `assignedRoles` for `software`, `security`, `projects`, and `all`; add only supplied details and working links.
- `certifications.js`: certification/course title, issuer, `completionDate`, description, credential URL, optional `certificatePdf` or `filePath`, and role assignments. Badges are optional.
- `securitySkills.js`: add `{ category, name }` records. The available category labels are listed there; categories with no configured skills are not displayed.
- `securityLabs.js`: add lab records with `id`, `title`, platform, category, objective, techniques, status, completion date, optional `writeUpUrl`, and optional `evidenceImage`.
- `ctfChallenges.js`: add completed challenge records with platform, category, difficulty, completion date, optional verified points, and write-up URL.
- `securityTimeline.js`: add milestones with title, description, date, status (`planned`, `ongoing`, or `completed`), and optional related URL.
- `resumes.js`: add only existing PDF records with title, target role, description, role assignments, and `filePath` such as `/resumes/software.pdf`; place local files in `public/resumes/`. Entries without a configured path are hidden.
- `contact.js`: add a verified email and profile URLs. Unconfigured channels are not shown.
- `summaries.js` and `contact.js`: add your own concise summary and biography. Hero and About media slots remain abstract until you set a real image or silent video in `public/`.

Coding-platform statistics are not fetched. Security platform pages are not scraped. Add only values you have verified; no usernames, links, projects, credentials, achievements, or metrics are prefilled.

## Accessibility

The interface supports keyboard focus, touch input, responsive layouts, and `prefers-reduced-motion`. Abstract artwork is CSS-generated and includes no person or portrait placeholder.
