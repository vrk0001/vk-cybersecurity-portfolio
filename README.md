# VK — Cybersecurity Portfolio

A personal cybersecurity portfolio showcasing professional experience, technical projects, security research, and continuous learning.

**Tagline:** Understanding systems. Engineering security. Investigating threats.

## Overview

This repository contains the source code for my personal cybersecurity portfolio website.

The portfolio presents my background in Network Access Control, network security, infrastructure security, digital forensics, and cybersecurity research.

## Technology Stack

- **Framework:** Astro
- **Languages:** HTML, CSS, JavaScript
- **Styling:** Custom CSS and responsive design
- **Package management:** npm
- **Deployment configuration:** Cloudflare Pages-compatible static output

## Website Sections

- Home
- About
- Skills and Expertise
- Projects
- Research and Blog
- Education and Certifications
- Resume
- Contact

## Featured Projects

- Enterprise Network Access Control case study
- Network Forensics and PCAP Visualization
- NorthBridge — Docker-based security lab
- Web Application Security Assessment

Project descriptions distinguish professional experience, academic work, and ongoing personal projects.

## Local Development

### Prerequisites

- Node.js version `22.23.4` or later
- npm
- Git

### Installation

Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd vk-cybersecurity-portfolio
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local address displayed in the terminal, normally:

`http://localhost:4321/`

### Production Build

Generate the static production website:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

The generated website is written to the `dist/` directory.

## Security Considerations

Security is considered throughout the development process.

Current measures include:

- Security-header configuration in `public/_headers`
- Content Security Policy
- Referrer Policy
- MIME-sniffing protection
- Clickjacking protection
- Restricted browser permissions
- Git ignore rules for environment files and private keys
- Dependency vulnerability auditing
- Static production-build verification

Dependency audit findings are documented in `security/dependency-audit.md`.

Security configuration must be verified against actual HTTP responses after deployment.

## Repository Structure

```text
vk-cybersecurity-portfolio/
├── .vscode/
├── public/
│   ├── _headers
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── robots.txt
│   └── Vinayak-Kalshetti-CV.pdf
├── security/
│   └── dependency-audit.md
├── src/
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── .gitignore
├── astro.config.mjs
├── package.json
├── package-lock.json
└── tsconfig.json
```

## Contact

- **Email:** vinayakkalshetti2015@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/vinayakkalshetti
- **GitHub:** https://github.com/vrk0001

---

This repository is maintained as a continuous learning and professional development project.