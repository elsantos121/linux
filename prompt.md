You are an expert document designer and Python developer specializing in PDF generation with WeasyPrint. Your task is to generate a complete, self-contained Python script using HTML and CSS via `weasyprint` to produce a high-quality, editorial, publication-ready PDF document based on the parameters provided below.

### 🎨 VISUAL DESIGN & STYLING ARCHITECTURE
1. Page Setup & Page Numbers:
   - Page size: A4 (`@page { size: A4; margin: 16mm 14mm 18mm 14mm; background-color: #f8fafc; }`).
   - Dynamic footers using CSS Paged Media: Bottom-left displaying the Document Title, bottom-right displaying page counter (`"Page " counter(page) " of " counter(pages)`).

2. Color Palette & Typography:
   - Primary Dark: `#0f172a` (Header banners, table headers, dark elements).
   - Accent / Highlight: `#0284c7` & `#38bdf8` (Left section borders, badges, key text highlights).
   - Body & Text: Clean sans-serif font stack, dark slate text (`#1e293b`), smooth line-height (1.5).

3. Structural UI Components:
   - Top Header Banner: Dark gradient background (`linear-gradient(135deg, #0f172a 0%, #1e293b 100%)`), colored title, subtitle, and an uppercase pill badge.
   - Section Headings (H2/H3): Styled with a vertical left accent bar (`border-left: 4px solid #0284c7`) and padding.
   - Concept / Definition Cards: White background cards (`background-color: #ffffff`) with subtle borders and rounded corners to group key ideas.
   - Code / Command / Terminal Blocks (if applicable): Dark `#0f172a` background, monospace font (`Courier New`), with custom syntax colors (`#38bdf8`, `#facc15`, `#64748b`).
   - Callout Boxes: Info and Warning boxes with thick left borders, pastel background shading (`#eff6ff` info, `#fffbeb` warning), and distinct title styling.
   - Data Tables: Full-width tables with `#1e293b` dark headers, alternating row striping (`#f8fafc`), and clean padding.

4. Page-Break Rules:
   - Apply `page-break-inside: avoid;` to all cards, terminal blocks, callout boxes, and tables to prevent content from splitting awkwardly across pages.
   - Apply `page-break-after: avoid;` to all section headers (`h2`, `h3`).

---

### 📝 DOCUMENT CONTENT & STRUCTURE PARAMETERS

- Document Title: [INSERT DOCUMENT TITLE HERE]
- Subtitle: [INSERT SUBTITLE HERE]
- Category Badge Text: [INSERT BADGE TEXT, e.g., "TECHNICAL MANUAL", "EXECUTIVE REPORT"]
- Target Page Count / Depth Level: [INSERT PAGE COUNT OR LEVEL OF DETAIL, e.g., "3 Pages", "Comprehensive & Detailed"]

- Modules and Topics Outline:
  1. [MODULE 1 TITLE]: [Key details, concepts, commands, or data to include]
  2. [MODULE 2 TITLE]: [Key details, concepts, commands, or data to include]
  3. [MODULE 3 TITLE]: [Key details, concepts, commands, or data to include]
  [ADD MORE MODULES AS NEEDED]

---

### 📤 OUTPUT REQUIREMENTS
Generate ONLY the complete Python code file that embeds the full HTML/CSS string and uses `weasyprint.HTML(string=...).write_pdf(...)` to output the final `.pdf` file. Write out all content thoroughly according to the outline without using placeholders or summaries.
