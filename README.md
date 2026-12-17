# Youth Ignite Advocacy Network (YIAN) Website

> **Igniting Youth. Transforming Communities.**
> *Empowered Youth, A Greater Nation.*

The official website of **Youth Ignite Advocacy Network (YIAN)**, a youth-focused advocacy and development organization in Sierra Leone. It presents the organization's mission, vision, objectives, values, programmes, governance and ways to get involved.

Built with plain **HTML, CSS and JavaScript**. There is no framework, no build step and no dependencies, so it is easy to edit and free to host.

---

## Live Site

<!-- Replace with your real link after deploying -->
`https://your-site-name.netlify.app`

---

## Features

**Design and interaction**
- Hero section with the founders and a Freetown backdrop
- Magnetic buttons that follow the cursor
- Cursor spotlight (soft gold glow) and a custom cursor
- 3D tilt cards with hover glow
- Scroll-reveal animations and animated counters
- Sticky navigation that changes style on scroll, with active-link highlighting
- Dropdown menus (About, What We Do, Our Approach, Get Involved)
- Smooth scrolling, scroll progress bar and a back-to-top button with a progress ring
- Fully responsive, with a mobile slide-in menu
- Automatic dark mode and reduced-motion support

**Content sections**
- Who We Are, Mission, Aim and Vision
- Objectives (9) and Core Values (7)
- Programmes and Focus Areas (6)
- Target Groups and Stakeholders
- Leadership (Founder and Co-Founder)
- Guiding Principles, Governance, Safeguarding and Inclusion
- Accountability and Transparency, Monitoring, Evaluation and Learning
- Partnerships, Sustainability and Risk Management
- Join, Support or Partner contact form

---

## Project Structure

```
yian-website/
├── index.html        # Page structure and content
├── css/
│   └── style.css     # All styling, colours and animations
├── js/
│   └── main.js       # Interactions, content rendering and the contact form
├── images/
│   ├── logo.jpg      # YIAN logo
│   ├── hero.jpg      # Hero background with the founders
│   ├── man.jpg       # Founder portrait
│   └── woman.jpg     # Co-Founder portrait
└── README.md
```

---

## Run It Locally

1. Download or clone the project:
   ```bash
   git clone https://github.com/YOUR-USERNAME/yian-website.git
   cd yian-website
   ```
2. Open the folder in **VS Code**.
3. Install the **Live Server** extension (by Ritwick Dey).
4. Right-click `index.html` and choose **Open with Live Server**.

The site opens at `http://127.0.0.1:5500` and refreshes when you save.

**Test on your phone:** connect the phone to the same Wi-Fi as your computer, then open `http://YOUR-COMPUTER-IP:5500` in the phone's browser.

---

## Contact Form Setup

The contact form uses [FormSubmit](https://formsubmit.co), a free service, to send messages to the organization's email: **yianetworksl.office@gmail.com**.

**One-time activation (required):**
1. Open the deployed site or Live Server.
2. Fill in the contact form and send a test message.
3. Check the inbox (and Spam folder) of the email address above.
4. Click **Activate** in the email from FormSubmit.

After this, every submission arrives as an email.

**To change the receiving email:** edit the address in `js/main.js`:
```js
fetch('https://formsubmit.co/ajax/YOUR-EMAIL@example.com', ...)
```
and update the `mailto:` links in `index.html`.

> The form only works when the site is opened from a real address (Live Server or a hosted site), not by double-clicking `index.html` from your files.

---

## Deploy for Free

### Option 1: Netlify (easiest)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag the project folder onto the page.
3. Your site is live at a `*.netlify.app` link. Rename it under **Site settings**.

### Option 2: GitHub Pages
1. Push the project to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder, then save.
4. Your site appears at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

### Option 3: Cloudflare Pages
Connect the GitHub repository at [pages.cloudflare.com](https://pages.cloudflare.com). Leave the build command empty and set the output directory to `/`.

> Check each host's free-plan terms before launching. For example, Vercel's free Hobby plan is limited to personal, non-commercial use.

### Custom Domain (optional)
A custom domain such as `youthignite.org` is bought from a registrar (for example Namecheap, Porkbun or Cloudflare Registrar) and is a yearly cost. After buying it, add it in your host's **Domain settings** and follow the DNS instructions. HTTPS is added automatically on the hosts above.

---

## Customize

| What to change | Where |
|---|---|
| Colours (navy and gold) | `:root` variables at the top of `css/style.css` |
| Objectives, values, programmes, principles and other lists | The `D` and `L` data objects in `js/main.js` |
| Page text, headings and menu | `index.html` |
| Logo and photos | Replace the files in `images/` (keep the same names) |
| Founder names and titles | The hero and Leadership sections in `index.html` |

---

## Tech Stack

- HTML5
- CSS3 (custom properties, grid, flexbox, animations)
- Vanilla JavaScript (IntersectionObserver, Fetch API)
- Google Fonts: Playfair Display and Inter
- FormSubmit for the contact form

---

## Browser Support

Works in current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile. The custom cursor and tilt effects appear only on devices with a mouse.

---

## Credits

- **Organization:** Youth Ignite Advocacy Network (YIAN), Sierra Leone
- **Founder and Executive Chairperson:** Ibrahim Bakarr Sidibay
- **Co-Founder and Co-Executive Chairperson:** Zellian Bondu Fears
- **Website development:** Moses Momoh Koroma

---

## License

© 2026 Youth Ignite Advocacy Network. All rights reserved.
The YIAN name, logo and photographs belong to the organization and may not be reused without permission.
