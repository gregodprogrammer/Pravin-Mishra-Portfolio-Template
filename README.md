# DMI Portfolio Website (Static HTML/CSS)

This repository contains a clean, professional-looking **static portfolio website** used in **DevOps Micro Internship (DMI)** Week 1 to practice:
- Linux basics
- Nginx hosting
- Deployment proof / ownership
- Production-style checks

✅ Students deploy this website on an Ubuntu VM using Nginx and keep it live for 24 hours.

---

## Who is this for?
- DMI students (beginner → intermediate)
- Anyone learning how to host a static site with Nginx on Linux

---

## What you will build
A portfolio-style website hosted on:
- **Ubuntu VM**
- **Nginx**
- Accessible via: `http://<public-ip>`

---

## Mandatory Ownership Proof (DMI Rule)
Before you deploy, you MUST edit the footer and add your details:

Original:

```html
<p>Crafted with <span>cloud</span> excellence by Pravin Mishra</p>
```

Add this line (example):

```html
<p><strong>Deployed by:</strong> DMI Cohort 2 | Greg Odi | Group 5 | Week 4 | 04-02-2026</p>

```

### Footer Feature (Day 2 Update)

- The deploy date is now generated dynamically using client-side JavaScript
- Format: DD Mon YYYY (e.g., 04 Feb 2026)
- Updates automatically every time the page loads

**Code added to index.html:**

```html
<footer ...>
  Pravin Mishra Portfolio v1.0 — Deployed on <span id="deployDate"></span> — By Greg Odi
</footer>

<script>
  const today = new Date();
  const day = today.getDate().toString().padStart(2, '0');
  const month = today.toLocaleString('default', { month: 'short' });
  const year = today.getFullYear();
  document.getElementById('deployDate').textContent = `${day} ${month} ${year}`;
</script>

✅ This proof must be visible in your browser screenshot submission.