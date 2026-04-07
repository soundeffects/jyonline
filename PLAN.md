# Personal Portfolio & Blog - Project Plan

## Project Overview

- **Project Name**: Broadsheet (personal portfolio/blog)
- **Type**: Static website with Astro + SolidJS
- **Core Functionality**: A personal site showcasing blog posts, portfolio work, resume, and external links with a distinctive neobrutalist/retroretrofuturism aesthetic
- **Target Users**: Recruiters, collaborators, readers of the blog, social media followers interested in projects

---

## Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | Astro 5.x | Excellent SSG, minimal JS shipped |
| Templates | Astro + HTML | Server-rendered templates, no client JS needed |
| Styling | Vanilla CSS + CSS Variables | Minimal dependencies, full control |
| Content (Posts) | Markdown (.md) | Free content authoring |
| Content (Data) | TOML (.toml) | Structured config/data |
| Images | Local / optimized | Astro Image component |
| Videos | Local / hosted | HTML5 video with fallback |
| Build Output | Static HTML/CSS | Deploys anywhere |

**No external UI libraries, no client-side frameworks.**

---

## Design System

### Aesthetic: Neobrutalism × Retrofuturism

**Neobrutalism**:
- Bold, high-contrast borders
- Primary colors: black, white, bold accent (amber/orange)
- Raw, unpolished typography
- Intentional asymmetry
- No drop shadows

**Retrofuturism**:
- CRT scanline overlays
- Pixelated or monospace typography
- Grid backgrounds (subtle)
- Glowing/terminal elements
- 80s-90s tech optimism

### Color Palette

```toml
[colors]
background = "#0a0a0a"        # Near black
foreground = "#f0f0f0"        # Off-white
primary = "#ff6b00"           # Amber/Orange
secondary = "#00ff9f"         # Terminal green
accent = "#ff00ff"            # Magenta (sparingly)
grid = "#1a1a1a"              # Subtle grid lines
border = "#f0f0f0"            # High contrast borders
muted = "#666666"             # Secondary text
paper-bg = "#f5f5f0"          # Faded paper white
paper-text = "#2a2a2a"         # Dark gray for paper content
paper-border = "#d0d0c8"       # Subtle paper edge
```

### Typography

- **Headings**: `"JetBrains Mono", monospace` (bold, uppercase)
- **Body**: `"IBM Plex Sans", sans-serif` (readable, geometric)
- **Code/Labels**: `"IBM Plex Mono", monospace`

### Visual Elements

1. **Background Dots**: Subtle 20px dot pattern using CSS radial gradient (on paper elements only)
2. **Scanlines**: CSS pseudo-element overlay with repeating linear gradient
3. **Moving Scanlines**: Endless downward animation (8s loop)
4. **CRT Flicker**: Subtle opacity animation on scanlines
5. **Neobrutalist Buttons**: Bold borders, solid background, no shadows, no transforms
6. **Glow Effects**: Text-shadow and box-shadow with accent colors
7. **Paper-Like Pages**: Layouts and content areas styled as printed paper (faded white, dot grid, muted text)
8. **E-Ink Transitions**: Fade-to-dark effect for paper elements transitioning
9. **CRT Elements**: Images/videos with scanline effect to convey screen content

### Design Inspiration: Paper & E-Ink

- **Pages and Layouts**: Styled as if printed on paper - off-white backgrounds, subtle grain, muted text colors, clean typography
- **Content Areas**: Blog posts, resume, links sections appear as paper documents
- **Images/Videos**: Only elements that display with CRT/scanline effects to differentiate from paper aesthetic
- **Glitch Effect**: CRT images/videos glitch on image change
- **E-Ink Fade**: Paper elements use gradual fade-to-dark transitions (not instant)

---

## Site Structure

```
/
├── src/
│   ├── components/          # Astro components
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── Navigation.astro
│   │   ├── ProjectList.astro
│   │   ├── BlogList.astro
│   │   ├── ProjectPreview.astro
│   │   ├── SocialPosts.astro
│   │   ├── GlitchImage.astro
│   │   └── ScanlineOverlay.astro
│   ├── content/             # Astro content collections
│   │   ├── blog/            # Blog posts (Markdown)
│   │   │   └── *.md
│   │   └── projects/        # Projects (Markdown)
│   │       └── *.md
│   ├── data/                # TOML files
│   │   ├── site.toml        # Global site config
│   │   ├── resume.toml      # Resume data
│   │   ├── links.toml       # External links
│   │   └── projects.toml    # Project metadata + social posts
│   ├── layouts/
│   │   ├── BaseLayout.astro
│   │   └── BlogPostLayout.astro
│   ├── pages/
│   │   ├── index.astro      # Home
│   │   ├── blog/
│   │   │   ├── index.astro
│   │   │   └── [slug].astro
│   │   ├── projects/
│   │   │   ├── index.astro
│   │   │   └── [slug].astro
│   │   ├── resume.astro
│   │   └── links.astro
│   └── styles/
│       ├── global.css
│       ├── variables.css
│       └── components.css
├── public/
│   ├── images/
│   └── videos/
├── astro.config.mjs
└── package.json
```

---

## Content Schema

### Projects (`src/data/projects.toml`)

```toml
[[projects]]
slug = "project-slug"
name = "Project Name"
description = "Brief description of the project"
year = 2024
category = "webapp"
tech = ["Astro", "SolidJS"]
heroImage = "/images/projects/project-slug/hero.jpg"
links = [
  { label = "Live", url = "https://..." },
  { label = "GitHub", url = "https://..." }
]

[[projects.social_posts]]
platform = "twitter"
url = "https://twitter.com/..."
date = "2024-01-10"
content = "Tweet text..."
# blog_post = "associated-blog-slug"  # Optional association
```

### Blog Posts (`src/content/blog/*.md`)

```markdown
---
title: "Post Title"
date: 2024-01-15
tags: ["tag1", "tag2"]
project: "project-slug"  # Optional: associates post with a project
draft: false
---

# Full content here...
```

**Description**: Auto-generated from first 50 words of content (not manually specified)

### Projects (`src/content/projects/*.md`)

```markdown
---
title: "Project Name"
year: 2024
category: "webapp"  # webapp, mobile, design, etc.
tech: ["Astro", "SolidJS", "TypeScript"]
heroImage: "/images/projects/project-slug/hero.jpg"
links:
  - label: "Live"
    url: "https://..."
  - label: "GitHub"
    url: "https://..."
---

# Project description...
```

**Associated Social Posts**: Defined in `projects.toml`, linked via project slug

### Resume (`src/data/resume.toml`)

```toml
[basics]
name = "Your Name"
title = "Software Engineer"
location = "City, Country"
email = "email@example.com"
website = "https://yoursite.com"
github = "https://github.com/username"
linkedin = "https://linkedin.com/in/username"

[[experience]]
company = "Company Name"
role = "Position"
start_date = "2022-01"
end_date = "Present"  # or "2023-12"
description = "What you did..."

[[education]]
institution = "University"
degree = "BSc Computer Science"
year = 2020

[[skills]]
categories = [
  { name = "Languages", items = ["TypeScript", "Python", "Rust"] },
  { name = "Frameworks", items = ["Astro", "SolidJS", "React"] },
  { name = "Tools", items = ["Git", "Docker", "Linux"] }
]
```

### Links (`src/data/links.toml`)

```toml
[[links]]
label = "GitHub"
url = "https://github.com/username"
icon = "github"

[[links]]
label = "Twitter"
url = "https://twitter.com/username"
icon = "twitter"
```

### Site Config (`src/data/site.toml`)

```toml
[site]
name = "Your Name"
tagline = "Developer, Designer, Writer"
description = "Personal site and blog"

[social]
default = "github"
```

---

## Pages

### 1. Home (`/`)
- Hero section with name, tagline, brief bio
- Featured blog posts (last 3)
- Featured projects (last 3)
- Quick links to resume/links
- Animated entrance sequence

### 2. Projects Index (`/projects`)
- List of projects (right side of page)
- Hovering a project shows preview image + description on the left (CRT-styled)
- Filter by category
- No hero images in list view

### 3. Project (`/projects/[slug]`)
- Full project details from markdown
- Timeline of associated blog posts
- Timeline of associated social posts (from projects.toml)
- Media gallery with CRT effects on images/videos
- Glitch effect when switching images in gallery
- Links to live/demo/repo

### 4. Blog (`/blog`)
- List of blog posts (no hero images, no cards)
- Filter by tags
- Search (client-side, minimal JS)
- Pagination

### 5. Blog Post (`/blog/[slug]`)
- Full markdown content styled as paper document
- Previous/Next navigation
- Related social posts in collapsible element (if project-associated)
- Auto-generated description from content

### 6. Resume (`/resume`)
- Parsed from resume.toml
- Print-friendly styles
- PDF download button (static file)

### 7. Links (`/links`)
- External links parsed from links.toml
- Large clickable cards
- Social icons

---

## Interactive Elements

### Animations (CSS Only)

1. **Page Load**: Staggered fade-in of sections
2. **Hover States**: 
   - Simple border color/shift on project list items
   - Color change on links
3. **Scroll**: Subtle parallax on grid background
4. **Scanlines**: Always-on CRT effect with 0.5 opacity, moving animation
5. **Page Transitions**: View Transitions API (Astro native)
6. **Glitch Effect**: CSS glitch animation on CRT images when source changes
7. **E-Ink Fade**: Gradual opacity fade (0.3s ease) for paper elements transitioning
8. **Project Hover Preview**: CSS-only hover behavior using sibling selectors or minimal inline JS

### Animation references
- "purple waves" background: https://codepen.io/plutocrat/pen/wBWVXeo
- CRT effect: https://codepen.io/msriki12/pen/wBwMzjq

### Astro Components (Server-Rendered)

1. **ProjectList**: Server-rendered list with hover preview behavior
2. **ProjectPreview**: CRT image/description preview on hover
3. **BlogList**: Server-rendered list view
4. **GlitchImage**: Image component with glitch class
5. **SocialPosts**: Collapsible details/summary element
6. **TagFilter**: Server-filtered or minimal client-side JS

---

## Implementation Steps

### Phase 1: Foundation
1. [ ] Initialize Astro project
2. [ ] Set up project structure (folders above)
3. [ ] Create CSS variables and global styles (paper aesthetic, CRT overlay)
4. [ ] Implement base layout with moving scanlines + dot-pattern paper elements
5. [ ] Add minimal inline JS only where needed (hover preview)

### Phase 2: Content System
1. [ ] Configure Astro content collections (blog, projects)
2. [ ] Create sample TOML data files (site, resume, links, projects with social posts)
3. [ ] Write sample markdown content
4. [ ] Build data fetching utilities (auto-description from content)
5. [ ] Implement project-to-blog/post association logic

### Phase 3: Core Components
1. [ ] Header + Navigation
2. [ ] Footer
3. [ ] ProjectList + ProjectPreview (Astro)
4. [ ] BlogList (Astro)
5. [ ] GlitchImage (Astro with CSS)
6. [ ] SocialPosts (using details/summary)
7. [ ] ScanlineOverlay

### Phase 4: Pages
1. [ ] Home page
2. [ ] Projects index + project detail (with timeline of blog/social posts)
3. [ ] Blog index + post (with collapsible social posts, paper-styled)
4. [ ] Resume page
5. [ ] Links page

### Phase 5: Polish
1. [ ] Add glitch effects for CRT images
2. [ ] Add e-ink fade transitions for paper elements
3. [ ] Implement View Transitions
4. [ ] Responsive design tweaks
5. [ ] SEO meta tags
6. [ ] Sitemap generation

### Phase 6: Deploy
1. [ ] Build and test
2. [ ] Deploy to Vercel/Netlify/Cloudflare Pages
3. [ ] Set up CI/CD (optional)

---

## Dependencies

```json
{
  "dependencies": {
    "astro": "^5.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0"
  }
}
```

**Minimal. No client-side frameworks.**

---

## Key Design Details

### Dot Pattern Background (Paper Elements)
```css
background-image: radial-gradient(circle, var(--paper-border) 1px, transparent 1px);
background-size: 20px 20px;
```

### Moving Scanline Overlay
```css
.scanlines::before {
  content: "";
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.15) 2px,
    rgba(0, 0, 0, 0.15) 4px
  );
  pointer-events: none;
  z-index: 9999;
  animation: scanline-move 8s linear infinite;
}

@keyframes scanline-move {
  from { background-position: 0 0; }
  to { background-position: 0 100px; }
}
```

### Neobrutalist Button (No Shadows, No Transforms)
```css
.btn {
  background: var(--primary);
  border: 3px solid var(--foreground);
  color: var(--foreground);
  padding: 0.75rem 1.5rem;
  font-family: var(--font-mono);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  transition: background-color 0.15s ease, color 0.15s ease;
}
.btn:hover {
  background: var(--foreground);
  color: var(--background);
}
```

### Paper-Styled Content Area
```css
.paper {
  background: #f5f5f0;        /* Faded paper white */
  color: #2a2a2a;              /* Dark gray, not black */
  border: 1px solid #d0d0c8;   /* Subtle paper edge */
  padding: 2rem;
  box-shadow: none;            /* No drop shadows */
}
```

### CRT Image/Video (Glitch on Change)
```css
.crt-image {
  position: relative;
  border: 3px solid var(--foreground);
}
.crt-image::after {
  content: "";
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.1) 2px,
    rgba(0, 0, 0, 0.1) 4px
  );
  pointer-events: none;
}
@keyframes glitch {
  0% { clip-path: inset(0 0 0 0); transform: translate(0); }
  20% { clip-path: inset(20% 0 60% 0); transform: translate(-2px, 2px); }
  40% { clip-path: inset(60% 0 10% 0); transform: translate(2px, -2px); }
  60% { clip-path: inset(10% 0 40% 0); transform: translate(-1px, 1px); }
  80% { clip-path: inset(40% 0 20% 0); transform: translate(1px, -1px); }
  100% { clip-path: inset(0 0 0 0); transform: translate(0); }
}
.crt-image.glitch {
  animation: glitch 0.3s ease-out;
}
```

### E-Ink Fade Transition
```css
.paper-fade {
  transition: opacity 0.3s ease;
}
.paper-fade:hover {
  opacity: 0.85;
}

---

## Assets to Prepare

1. **Profile photo** (if desired) - square, ~200px
2. **Resume PDF** - static file in public/
3. **Portfolio screenshots** - 16:9 aspect ratio preferred
4. **Favicons** - simple, bold design matching aesthetic

---

## Future Enhancements (Optional)

- RSS feed
- Blog post comments (Giscus or similar)
- Newsletter signup
- Dark/light theme toggle
- Reading time estimates
- Image lazy loading with blur hash
- Custom 404 page with retro game aesthetic
