---
name: resume-format-style
description: HTML/CSS design system, layout specifications, typography, and PDF print formatting guidelines for resumes.
---

# Resume Format & Style Design System

This skill defines the technical formatting, CSS design system, HTML structure specifications, and PDF print layout guidelines for single-file HTML resumes.

---

## 1. Core Visual Specifications & Design Tokens

### Typography
* **Font Family**: `'Inter', -apple-system, sans-serif`
* **Line Height**: `1.6` (screen view), `1.5` (print view)
* **Body Size**: `12px` for screen body copy; `11px` for print body copy.

### Color Palette (CSS Variables)
* `--text-dark`: `#111827` (almost black; used for main headings and descriptions)
* `--text-light`: `#111827` (keep supporting text black for resume compliance)
* `--accent`: `#2563eb` (royal blue; restricted to the email address and LinkedIn URL)
* `--border`: `#e5e7eb` (light gray)

---

## 2. Component Layout Specifications

1. **Resume Container (`body`)**:
   * Max width: `600px`
   * Desktop padding: `40px`
   * Print padding: `0`; use `@page` margins of `10mm 12mm` instead.

2. **Main Header (`header`)**:
   * Centred alignment (`text-align: center`).
   * `h1` (Name): full name in source-text uppercase or Title Case, `font-weight: 700`, `font-style: normal`, `font-size: 24px`, and letter-spacing `-0.025em`.
   * `.contact`: `11px` font-size, margin-top `10px`, black text; only email and LinkedIn may be blue.

3. **Section Headings (`h2`)**:
   * Size: `13px`, `font-weight: 600`.
   * Uppercase, letter-spacing `0.05em`.
   * Border bottom: `2px solid var(--text-dark)`.
   * Padding bottom: `4px`.
   * Margins: margin-top `25px` (or `20px` in print), margin-bottom `12px` (or `8px` in print).
   * Prefix every section title with a visible bullet, for example `<h2>• Education</h2>`.
   * Set the heading colour explicitly to `--text-dark`/black in both screen and print CSS.

4. **General Entries (`.entry`)**:
   * Margin bottom: `16px` (or `12px` in print).
   * `.entry-header` (Company/Org name & timeline): `display: flex`, `justify-content: space-between`, baseline aligned, `font-weight: 600`, size `13px`.
   * `.entry-sub` (Title & Location): `display: flex`, `justify-content: space-between`, baseline aligned, italic, black, size `12px`, margin-bottom `4px`.
   * Degree names in Education must be non-italic.
   * Bullet list (`ul`): `padding-left: 20px`, size `12px`, color `--text-dark`. Individual `li` elements have `margin-bottom: 4px`.

5. **Skill Blocks (`.skill-group`)**:
   * Margin-bottom: `8px`, size `12px`.
   * Labels (`.skill-label`): `font-weight: 600`, color `--text-dark`.

---

## 3. Structural & Layout Rules

### Section Ordering & Weighting
* Evaluate the relevance weight of projects and work experiences to determine optimal section order for the target role.
* If technical projects are more relevant, place **Technical Projects** before **Work Experience**.

### Project & Timeline Formatting
* **Project Dates**: Include completion or development years aligned to the right in `.entry-header`.

---

## 4. PDF & Print Optimization

* **Single/Double Page Fit**: Ensure margins and padding allow the resume to compile cleanly to 1 or 2 PDF pages without orphaned headers or trailing overflow lines.
* **Print Styles**: Use `@media print` rules to optimize font sizes and line heights for printing.
* **Page-Break Spacing**: If manual `<br>` tags are needed to push a section cleanly to the next page, include 3–4 extra `<br>` tags (5–6 total) to prevent top-margin compression on the next page.

---

## 5. Mandatory Resume QA Checklist

Apply every check to the main resume and all role variants before delivery:

1. **Degree styling**: Render all degree names in non-italic type.
2. **Spelling**: Treat red spell-check highlights as errors. Use consistent British/Singapore English, including `Medallist`, `honours`, `modelling`, `optimised`, `standardised`, `analyse`, `behaviours`, `localisation`, and `customised`.
3. **Bullets**: Include bullet points in every resume section; render skill categories as a semantic bullet list.
4. **Colour**: Render all text in black. Only the email address and LinkedIn URL may be blue.
5. **Typography**: Use one font size for every section heading and one consistent body-text size within sections. Use weight, not size changes, for entry emphasis.
   * Render the full name bold, non-italic, and directly encoded as uppercase or Title Case in the HTML source.
   * Render every section title explicitly black with a visible leading bullet.
6. **Dates**:
   * Use one date format within each section.
   * Abbreviate all displayed month names consistently when months are shown.
   * Use an en dash with one space on each side (` – `) for ranges.
   * Keep all dates bold, non-italic, right-aligned, and visually consistent.
   * Order entries in reverse chronological order within every section.
   * Do not invent missing months solely to make date precision match; reduce display precision when necessary.
7. **Validation**: Inspect every HTML resume and its print CSS for colour, bullets, dates, typography, ordering, and likely clipping. Do not generate or modify PDFs unless the user explicitly requests PDF output.
