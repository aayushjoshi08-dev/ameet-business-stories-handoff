DR AMEET PAREKH — BUSINESS STORIES — TEAM HANDOFF

FORMAT
Static website handoff ZIP: editable HTML, CSS and JavaScript plus this implementation note. No framework, build step or dependency is required for the browsing preview.

OPEN THE PREVIEW
Extract the entire ZIP, then open index.html in a browser. Keep all files together. Use the navigation to browse the story library, read individual stories, inspect the story submission form and methodology page.

FILES
index.html — Landing page, programme and industry filters, story cards
story.html — Story detail template driven by the URL query parameter
write.html — Guided submission form and upload fields
methodology.html — Public editorial methodology
style.css — Responsive styling
app.js — Story data, filtering, story detail and form validation

WHAT WORKS IN THE STATIC PREVIEW
- Programme tabs: All, BSA, BSB, COBE, PLATINUMM
- Industry and challenge filters, plus keyword search
- Five source-attributed example stories
- Story detail pages with a consistent four-part narrative
- Form required-field checks and media size checks
- Mobile and desktop layouts
BSA/BSB show an honest empty state until approved stories are available.

SUBMISSION AND MEDIA INTEGRATION
The form is a front-end handoff. It DOES NOT transmit submissions while SUBMISSION_ENDPOINT in app.js is blank. The page explicitly says this on attempted submission. Connect a production endpoint accepting multipart/form-data and configure SUBMISSION_ENDPOINT, then test uploads and failure handling. Do not publish submissions directly. Store files securely, keep email private, record timestamped publication consent separately from optional marketing consent, and add moderation status (pending, approved, rejected). Display approved records only. A published record should expose only approved fields and media. Protect the review dashboard with owner authentication. Consider file scanning, rate limiting, spam checks, media type validation, storage limits and removal requests.

STORY DATA
The five example accounts in app.js are condensed adaptations of existing material from https://ameetparekh.com/program/ and https://ameetparekh.com/dr-ameet-parekh-reviews/. Confirm names, details, results, programme classification and publication/media rights before launch. The examples use initials rather than unlicensed portraits. Replace the local stories array with approved data from your content system when the backend is connected.

DEPLOYMENT
Upload index.html, story.html, write.html, methodology.html, style.css and app.js together to your host. Link /stories, /stories/write and /stories/methodology using your site's preferred routing or redirects. If your host uses clean URLs, adjust internal links accordingly. Integrate the site's approved logo, typography and navigation. This preview is separate from the current ameetparekh.com website.

BEFORE PUBLIC LAUNCH
- Connect, secure and test submission, photo and video uploads, owner review, approval and rejection.
- Check browser display on desktop and mobile, including filters and form errors.
- Verify all story facts, result timeframes, source links and media rights.
- Finalise consent copy, privacy/retention policy and contact route with the site owner.
- Add analytics and SEO metadata/canonical URLs for the production domain.

The separately built private working site at https://ameet-business-stories.clearhawk4.chatgpt.site includes a server-backed pending review flow. This ZIP is the editable static handoff requested in the format of the supplied BSB package; it is not an export of that site's server and database.
