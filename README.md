# Uday Mankar — Portfolio

A responsive, editorial-style portfolio built with Next.js, React, TypeScript, Tailwind CSS, and Framer Motion. The project is configured for **static export** and can be hosted on Namecheap shared hosting or any static web host.

## Features

- Responsive layout with desktop navigation and mobile menu
- Profile, selected projects, skills, education, certifications, and contact sections
- Resume download from `public/resume.pdf`
- Animated section entrances with reduced-motion support
- Client-side contact form using Web3Forms
- SEO metadata and social previews

## Tech stack

- Next.js 16 / React 19
- TypeScript
- Tailwind CSS 4
- Framer Motion
- Lucide icons

## Run locally

Requirements: a supported Node.js version and npm.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Build the static website

The repository's `next.config.ts` uses `output: "export"`. Configure the Web3Forms key before building:

```bash
# macOS / Linux
NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY=your_web3forms_key npm run build
```

On Windows PowerShell:

```powershell
$env:NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY="your_web3forms_key"
npm run build
```

Next.js generates the deployable static website in the `out/` directory. Upload the **contents** of `out/` to the domain's document root (usually `public_html`) in Namecheap cPanel. Do not upload the source project as the website.

## Contact form

The form sends submissions directly to Web3Forms from the browser. The access key is a public client-side key and is embedded at build time through `NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY`. Set it in the build environment before running `npm run build`. No Next.js API server is required.

## Deploy to Namecheap

1. Build the project with the Web3Forms environment variable configured.
2. Open the generated `out/` folder.
3. Upload all files and folders inside `out/` to the Namecheap domain's document root, typically `public_html`.
4. Make sure `index.html` is directly inside that document root.
5. Enable SSL for the domain in Namecheap and verify the site over HTTPS.

## Repository

https://github.com/udaymankar/Portfolio-Website
