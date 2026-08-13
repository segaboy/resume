# Repository operating rules

- This is the public web resume. GitHub Pages deploys branch `main` from `/`.
- Preserve the established visual design unless the user explicitly requests a visual change. A DOCX-driven synchronization normally changes resume content, not `styles.css`.
- Treat the current HTML/CSS implementation as the presentation authority. Preserve the fixed translucent header, headshot rotation, terminal-command headings, color palette, animated Docker background, card/section patterns, responsive intent, and Docker instructions.
- Preserve working asset paths and filename capitalization. GitHub Pages and Linux containers are case-sensitive.
- Do not remove images, logos, backgrounds, headshots, icons, credential links, social links, or Docker instructions merely because they are absent from a DOCX.
- Keep the current public downloadable DOCX at `documents/Dean-Howell-Resume.docx`. Historical DOCX versions and internal project notes belong only in the private HQ repository.
- Keep job-targeted title lines, phone numbers, precise location, and remote-status metadata in the DOCX by default. Do not place them in the visible HTML unless the user explicitly requests it; the web header should normally remain limited to name, email, and social links.
- Before publishing, inspect branch/status/HEAD, review the diff, validate HTML, verify every local asset reference, check external links for accidental changes, and render at desktop and narrow/mobile widths.
- After material changes, verify the deployed site at `https://segaboy.github.io/resume/`.
- Use the smallest reasonable diff and do not perform unrelated redesigns, refactors, or cleanup.
- Never commit secrets, private archives, bootstrap conversations, credentials, tokens, or local environment data.
