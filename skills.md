## Skill Name: Lean Storefront Generator

### Purpose

Generate a high-performance, single-page static e-commerce storefront designed to act as a WhatsApp Sales Filter for zero-budget businesses.

The generated output must be production-ready and deployable to GitHub Pages with no backend dependencies.

This skill prioritizes:

* Mobile-first performance
* Conversion optimization
* Minimal JavaScript footprint
* Clean, readable code
* Maintainability via CSV product updates

---

## Environment Constraints

The generated solution MUST:

* Work on GitHub Pages
* Use static HTML + Vanilla JavaScript only
* Use Tailwind CSS via CDN
* Not use Node.js
* Not require a backend
* Not require a database
* Not use build tools
* Not use third-party JS libraries
* Not use frameworks (React, Vue, Alpine, etc.)

Everything must run client-side.

---

## Data Architecture

Products must be loaded from:

```
/products.csv
```

The CSV must follow this structure:

```
id,name,price,category,image,description
```

Rules:

* No hardcoded product data inside HTML
* All products must be dynamically injected
* CSV parsing must be done manually in vanilla JS
* Handle basic CSV formatting safely

---

## Functional Requirements

### 1. Dynamic Product Rendering

* Fetch products.csv using fetch()
* Parse CSV
* Inject product cards into a responsive grid
* 2 columns on mobile
* 3–4 columns on desktop
* Lazy-load images
* Format prices properly

Each card must include:

* Image
* Name
* Price
* Short description
* Category label
* WhatsApp CTA button

---

### 2. Category Filtering

Include filter buttons:

* All
* Shoes
* Shirts
* Bags

Requirements:

* Instant client-side filtering
* No page reload
* Active button state styling
* Smooth visual feedback

---

### 3. WhatsApp Smart Link Generation

Each product must generate a WhatsApp URL:

```
https://wa.me/NUMBER?text=ENCODED_MESSAGE
```

The auto-filled message must include:

* Product Name
* Product ID
* Price

Message template:

```
Hi, I want to order:

Product: {name}
ID: {id}
Price: GH₵ {price}

Please confirm availability.
```

The message must be dynamically URL-encoded.

The WhatsApp number must be defined as a single configurable constant in the script.
The price in the WhatsApp message must include the currency symbol (GHS) to prevent any price disputes during the chat."

---

## Conversion Layer Requirements

The storefront must include:

1. Hero Section

   * Brand name
   * Positioning headline
   * Trust signal text
   * Clear CTA

2. Sticky WhatsApp Button (mobile only)

3. Visible pricing (no hidden pricing)

4. Scarcity messaging (light but present)

This is not a full checkout system.
This is a sales qualification layer.

---

## Performance Requirements

The generated code must:

* Use defer for scripts
* Avoid unnecessary reflows
* Minimize DOM operations
* Use semantic HTML
* Use loading="lazy" for images
* Avoid large inline scripts
* Be Lighthouse Mobile optimized (target 90+)

Assume users are on slow 3G connections.

---

## Output Requirements

When this skill is executed, it must return:

1. Complete `index.html`
2. Example `products.csv`
3. Short deployment instructions for GitHub Pages
4. Clear instructions for updating product data

No explanations.
No commentary.
Return clean production-ready code blocks.

---


