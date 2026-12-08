# ISRAEL VICTOR | Professional Book Marketing

A six-page static website built with HTML5, CSS3, and vanilla JavaScript.
No frameworks, no build tools, no dependencies to install.

Business: Professional book marketing for authors at every stage.
Owner: Israel Victor
Email: israelvictor.books@gmail.com

---

## 1. Project Overview

This website presents Israel Victor's professional book marketing services to
authors. It consists of six separate pages sharing one stylesheet and one
consistent editorial design system.

| File           | Purpose                                                                  |
|----------------|--------------------------------------------------------------------------|
| index.html     | Homepage: hero, experience figures, introduction, services preview, why-work-with-me, final CTA |
| services.html  | All seven service categories with every individual service described     |
| about.html     | Professional introduction, approach, values, and working relationship   |
| faq.html       | Fourteen questions in an interactive accordion                          |
| pricing.html   | Three editable packages, how pricing works, standards, final CTA        |
| contact.html   | Contact details and the Formspree enquiry form                          |
| style.css      | The complete shared design system, all animations, and responsive rules |
| my logo.png    | Your logo (supplied by you, exact filename preserved)                   |
| images/        | Local copies of the website photographs (see setup step 2)              |
| README.md      | This documentation                                                       |

The logo appears on Home, About Me, and Contact Me only. Services, FAQ, and
Pricing use text branding by design.

---

## 2. Viewing the Website Locally

Open `index.html` directly in a browser (double-click it, or right-click and
choose Open With), or use the VS Code Live Server extension:

1. Install the "Live Server" extension in VS Code.
2. Right-click `index.html` and choose "Open with Live Server".
3. Click through the navigation to check every page.

No build step, npm install, or compilation is required. The site is plain
static HTML, CSS, and JavaScript.

---

## 3. Setup Checklist (Do These Once)

### Step 1: Add your logo

Place your logo file in the project root, next to `index.html`, with the
exact filename:

```
my logo.png
```

Do not rename it. The site already references it correctly and constrains it
to a maximum height of 46px in the header and 40px in the footer while
preserving its original proportions. If the file is absent, the header
automatically shows text branding only, so nothing breaks.

### Step 2: Download the images into the images/ folder

Every photograph currently references a local file first, with an automatic
fallback to its Unsplash CDN copy if the local file is missing. The site
displays correctly either way, but local copies are faster, permanent, and
work offline. Create the `images/` folder and save each file using the exact
filename below:

| Save as                             | Used on      | Source |
|-------------------------------------|--------------|--------|
| images/hero-library.jpg             | Home (hero)  | https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=1920&q=80 |
| images/editorial-study-books.jpg    | Home         | https://images.unsplash.com/photo-1457369804613-52c61a468e7d?auto=format&fit=crop&w=1000&q=85 |
| images/marketing-planning.jpg       | Home         | https://images.unsplash.com/photo-1512820790803-83ca734da794?auto=format&fit=crop&w=900&q=85 |
| images/services-branding.jpg        | Services     | https://images.unsplash.com/photo-1544947950-f32e4e02854b?auto=format&fit=crop&w=900&q=85 |
| images/services-advertising.jpg     | Services     | https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=900&q=85 |
| images/services-outreach.jpg        | Services     | https://images.unsplash.com/photo-1476275466078-4007374efbbe?auto=format&fit=crop&w=900&q=85 |
| images/services-discoverability.jpg | Services     | https://images.unsplash.com/photo-1497633762265-9d179a990aac?auto=format&fit=crop&w=900&q=85 |
| images/services-author-brand.jpg    | Services     | https://images.unsplash.com/photo-1455390582262-044cdead277a?auto=format&fit=crop&w=900&q=85 |
| images/services-publicity.jpg       | Services     | https://images.unsplash.com/photo-1512756290469-ec264b7fbf87?auto=format&fit=crop&w=900&q=85 |
| images/services-strategy.jpg        | Services     | https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=900&q=85 |
| images/about-library.jpg            | About        | https://images.unsplash.com/photo-1519682337058-a94d519337bc?auto=format&fit=crop&w=900&q=85 |

To download: open each URL, right-click the image, choose "Save image as",
and use the filename from the left column. Keep filenames exactly as shown.

### Step 3: Localize the hero background (optional but recommended)

The homepage hero background is still loaded from the CDN inside
`style.css`, Section 6, in the `.hero-backdrop` rule. To serve it locally,
download the hero image from the table above into `images/hero-library.jpg`
and replace the URL in that rule with:

```css
background: url("images/hero-library.jpg") center / cover no-repeat;
```

### Step 4: Test the contact form (required)

The enquiry form submits to your Formspree endpoint:

```
https://formspree.io/f/xeakokqb
```

This form has NOT been live-tested. Before going live, submit one real test
enquiry and confirm it arrives at the email connected to your Formspree
account. If it does not arrive, log in at formspree.io and confirm the form
is active and pointed at the correct notification email.

Test procedure:
1. Open contact.html in the browser.
2. Fill in every field and submit.
3. Confirm the success message appears on the page.
4. Check the inbox connected to your Formspree account.

### Step 5: Add real prices (when ready)

In pricing.html, each package shows "Price Upon Enquiry" inside a
`.price-placeholder` span. An HTML comment in that file marks the exact
location. Replace that text with your price, for example: $450. You may then
shorten the "How Pricing Works" section accordingly. No other changes are
needed.

---

## 4. Design System Reference

Brand colors (defined as CSS custom properties in `style.css`):

| Token            | Value     | Use                                          |
|------------------|-----------|----------------------------------------------|
| --navy           | #142536   | Depth, authority, navy sections              |
| --navy-deep      | #0D1A28   | Header, footer, hero base                    |
| --ivory          | #F5F0E6   | Warm reading backgrounds                    |
| --gold           | #B69A62   | Refined accents, buttons, rules, highlights |
| --gold-deep      | #8A6D34   | Gold text on light backgrounds              |

Typography:
- Headings: Cormorant Garamond (serif, editorial)
- Body: Plus Jakarta Sans (sans-serif, highly readable)
- Both loaded from Google Fonts with system serif and sans-serif fallbacks.

Layout language: editorial hairline rules, numbered ledgers, gold-framed
imagery, alternating section backgrounds (light, ivory, cream, navy), and a
double-bordered call-to-action band shared across pages.

---

## 5. Animations and Interaction

All animations live inside `style.css`. No separate animation files exist.

- Hero: staggered fade-up entrance for eyebrow, headline, text, and buttons.
- Hero background: a very slow 26-second zoom that stops under reduced-motion.
- Scroll reveals: sections fade and slide in using IntersectionObserver,
  with staggered delays for grouped content (`.stagger-group`).
- Navigation: animated gold underline on hover, clear active state.
- Mobile menu: full-screen panel with sequentially revealed links.
- Images: subtle zoom on hover (`.media-zoom`).
- FAQ: smooth height-based accordion, one answer open at a time.
- Buttons: lift, shadow, and color transitions with visible focus states.
- Page entry: a soft 0.45s fade on load.

Reveal animations only activate when JavaScript flags the page with the
`js-loaded` class, so content can never stay hidden if scripts fail.

Accessibility: `prefers-reduced-motion: reduce` disables all animation.
Keyboard users get a skip link, visible focus outlines, and Escape closes
the mobile menu.

---

## 6. Responsive Behavior

- 1000px and below: navigation switches to the hamburger menu.
- 920px and below: editorial grids stack into single columns.
- 980px and below: pricing packages stack.
- 700px and below: metrics stack; hero and CTA buttons become full width.
- 560px and below: form fields and footer columns become single column.

The layout uses no fixed pixel widths for content, so there is no horizontal
overflow at any size.

---

## 7. SEO and Performance

Every page has a unique title, meta description, semantic HTML structure,
one `<h1>`, correctly nested headings, descriptive image alt text, a
responsive viewport declaration, and lazy-loaded images. No scripts or
libraries are loaded beyond Google Fonts.

---

## 8. Pre-Launch Testing Checklist

Run through this after completing the setup steps:

- [ ] All six HTML files open without errors.
- [ ] Every navigation link and CTA button reaches the correct page.
- [ ] The active navigation state is correct on each page.
- [ ] Logo appears on Home, About, and Contact only.
- [ ] All images display (check the browser console for 404s).
- [ ] Mobile menu opens, links work, Escape closes it.
- [ ] FAQ items open and close smoothly.
- [ ] Contact form: validation catches empty fields and bad emails.
- [ ] Contact form: a real submission arrives in your inbox.
- [ ] Pricing placeholders still read "Price Upon Enquiry" (or your prices).
- [ ] No horizontal scrolling at phone and tablet widths.
- [ ] Console shows no JavaScript errors on any page.

---

## 9. Deployment

Because the site is fully static, it can be hosted anywhere:

- Netlify: drag the project folder into the dashboard.
- GitHub Pages: push the files to a repository and enable Pages.
- Cloudflare Pages, Vercel, or any standard web host.

Keep filenames and casing exactly as they are. Upload `my logo.png` and the
`images/` folder together with the HTML and CSS files.

---

## 10. Items Not Verified by the Developer

Recorded honestly:

1. The Formspree form has not been tested with a real submission. It needs
   the live test described in setup step 4.
2. The images were integrated through CDN references with local-first
   paths. Local copies must be downloaded manually per the table in step 2;
   the download itself has not been performed here.
3. Cross-browser behavior was designed defensively (no flex gap reliance,
   aspect-ratio with object-fit fallback behavior) but should be spot-checked
   in the browsers you care about, especially older Safari.

For changes, questions, or revisions, revisit the conversation where this
project was built and request the specific file to be updated.