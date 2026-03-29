# PixoBuild Website Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redesign pixobuild.com into an immersive visual showcase with 7 sections, scroll animations, glassmorphism effects, and swap-ready image containers — all as static HTML/CSS with a tiny JS snippet.

**Architecture:** Single-page static site. `index.html` contains all 7 sections with semantic HTML. `style.css` contains all styles including CSS custom properties, animations, glassmorphism, responsive breakpoints, and reduced-motion support. One `<script>` block at the end of `index.html` handles IntersectionObserver for scroll-triggered animations. No build tools or frameworks.

**Tech Stack:** HTML5, CSS3 (custom properties, grid, flexbox, keyframes, backdrop-filter, scroll-driven animations), vanilla JavaScript (IntersectionObserver only)

**Spec:** `docs/superpowers/specs/2026-03-29-site-redesign-design.md`

**IMPORTANT — Use the `frontend-design` and `ui-ux-pro-max` skills when implementing each task.** These skills provide high-quality, production-grade design patterns. Invoke them before writing any HTML/CSS. The spec describes structure and content; the skills ensure the visual execution is polished and engaging, not generic.

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `index.html` | Rewrite | All 7 sections, nav, script block |
| `style.css` | Rewrite | All styles, animations, responsive |
| `privacy.html` | Keep | No changes |
| `terms.html` | Keep | No changes |
| `logo.png` | Keep | Existing logo asset |
| `CNAME` | Keep | Domain config |
| `.gitignore` | Create | Ignore `.superpowers/` directory |

---

### Task 1: Foundation — CSS Custom Properties, Reset, Base Styles, Nav

**Files:**
- Rewrite: `style.css` (start fresh — the entire file will be rebuilt across all tasks)
- Rewrite: `index.html` (start with nav + empty section scaffolding)

**Context:** This task sets up the design system foundation and the navigation bar. All subsequent tasks build on these custom properties and base styles. Invoke the `ui-ux-pro-max` skill for color system and typography guidance. Invoke `frontend-design` for the nav implementation.

- [ ] **Step 1: Create `.gitignore`**

Create `.gitignore` in the project root:

```
.superpowers/
.DS_Store
```

- [ ] **Step 2: Write CSS custom properties and reset**

Write `style.css` starting with the design token variables and CSS reset. Include ALL custom properties from the spec:

```css
:root {
    /* Backgrounds */
    --bg-primary: #0f1119;
    --bg-secondary: #1a1d29;
    --bg-card: #1e2233;
    --bg-card-hover: #252a3d;

    /* Text */
    --text-primary: #f0f2f8;
    --text-secondary: #9ca3b8;
    --text-muted: #6b7280;

    /* Accents */
    --accent-blue: #3b82f6;
    --accent-cyan: #22d3ee;
    --accent-purple: #8b5cf6;
    --accent-blue-glow: rgba(59, 130, 246, 0.15);
    --accent-cyan-glow: rgba(34, 211, 238, 0.1);
    --accent-purple-glow: rgba(139, 92, 246, 0.1);

    /* Borders */
    --border-color: rgba(255, 255, 255, 0.08);
    --border-color-hover: rgba(59, 130, 246, 0.3);

    /* Glassmorphism */
    --glass-bg: rgba(30, 34, 51, 0.6);
    --glass-blur: blur(20px);

    /* Radii */
    --radius: 12px;
    --radius-lg: 20px;
    --radius-xl: 36px;

    /* Font */
    --font: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

    /* Transitions */
    --transition-fast: 0.2s ease;
    --transition-medium: 0.3s ease;
}

*, *::before, *::after {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    -webkit-text-size-adjust: 100%;
}

body {
    font-family: var(--font);
    background: var(--bg-primary);
    color: var(--text-primary);
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
    overflow-x: hidden;
}

a {
    color: var(--accent-blue);
    text-decoration: none;
    transition: color var(--transition-fast);
}

a:hover {
    color: var(--accent-cyan);
}

img {
    max-width: 100%;
    display: block;
}

.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 24px;
}
```

Also add the shared utility classes:

```css
/* Gradient text */
.text-gradient {
    background: linear-gradient(135deg, var(--accent-blue), var(--accent-cyan));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

/* Section shared styles */
.section-title {
    font-size: 2.4rem;
    font-weight: 800;
    text-align: center;
    letter-spacing: -0.02em;
    margin-bottom: 12px;
}

.section-subtitle {
    text-align: center;
    color: var(--text-secondary);
    font-size: 1.1rem;
    margin-bottom: 56px;
}

/* Scroll animation base */
.animate-on-scroll {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}

.animate-on-scroll.visible {
    opacity: 1;
    transform: translateY(0);
}

/* Stagger delays */
.stagger-1 { transition-delay: 0.1s; }
.stagger-2 { transition-delay: 0.2s; }
.stagger-3 { transition-delay: 0.3s; }
.stagger-4 { transition-delay: 0.4s; }
.stagger-5 { transition-delay: 0.5s; }
.stagger-6 { transition-delay: 0.6s; }

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
    .animate-on-scroll {
        opacity: 1;
        transform: none;
    }
}
```

- [ ] **Step 3: Write nav styles**

Add to `style.css`:

```css
/* Navigation */
.nav {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    background: rgba(15, 17, 25, 0.85);
    backdrop-filter: var(--glass-blur);
    -webkit-backdrop-filter: var(--glass-blur);
    border-bottom: 1px solid var(--border-color);
}

.nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 64px;
}

.nav-brand {
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--text-primary);
    font-weight: 700;
    font-size: 1.15rem;
}

.nav-brand:hover { color: var(--text-primary); }

.nav-logo {
    width: 36px;
    height: 36px;
    border-radius: 8px;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 28px;
}

.nav-links a {
    color: var(--text-secondary);
    font-size: 0.9rem;
    font-weight: 500;
    transition: color var(--transition-fast);
}

.nav-links a:hover { color: var(--text-primary); }

/* Buttons */
.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 10px 24px;
    background: var(--accent-blue);
    color: #fff;
    font-weight: 600;
    font-size: 0.95rem;
    border-radius: 10px;
    border: none;
    cursor: pointer;
    transition: all var(--transition-fast);
}

.btn:hover {
    background: #2563eb;
    color: #fff;
    transform: translateY(-1px);
    box-shadow: 0 8px 24px rgba(59, 130, 246, 0.3);
}

.btn-sm { padding: 7px 18px; font-size: 0.85rem; border-radius: 8px; }
.btn-lg { padding: 14px 36px; font-size: 1.05rem; border-radius: 12px; }

.btn-ghost {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.1);
    color: var(--text-primary);
}

.btn-ghost:hover {
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.2);
    color: var(--text-primary);
    box-shadow: none;
}
```

- [ ] **Step 4: Write the HTML scaffold with nav and empty sections**

Write `index.html` with the full document structure, nav, and placeholder `<section>` tags for all 7 sections. Each section should have its `id` attribute set:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PixoBuild — Turn Photos Into Building Brick Instructions</title>
    <meta name="description" content="PixoBuild converts your photos and 3D scans into step-by-step building brick instructions. Scan, build, create.">
    <link rel="icon" type="image/png" href="logo.png">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Navigation -->
    <nav class="nav">
        <div class="container nav-inner">
            <a href="/" class="nav-brand">
                <img src="logo.png" alt="PixoBuild" class="nav-logo">
                <span>PixoBuild</span>
            </a>
            <div class="nav-links">
                <a href="#features">Features</a>
                <a href="#how-it-works">How It Works</a>
                <a href="#download" class="btn btn-sm">Download</a>
            </div>
        </div>
    </nav>

    <!-- Section 1: Hero -->
    <section id="hero" class="hero">
        <!-- Task 2 -->
    </section>

    <!-- Section 2: Visual Demo Flow -->
    <section id="how-it-works" class="demo-flow">
        <!-- Task 3 -->
    </section>

    <!-- Section 3: Features Showcase -->
    <section id="features" class="features">
        <!-- Task 4 -->
    </section>

    <!-- Section 4: Difficulty Levels -->
    <section id="difficulty" class="difficulty">
        <!-- Task 5 -->
    </section>

    <!-- Section 5: Use Cases Gallery -->
    <section id="use-cases" class="use-cases">
        <!-- Task 6 -->
    </section>

    <!-- Section 6: Coming Soon -->
    <section id="coming-soon" class="coming-soon">
        <!-- Task 7 -->
    </section>

    <!-- Section 7: Download CTA -->
    <section id="download" class="download">
        <!-- Task 8 -->
    </section>

    <!-- Footer -->
    <footer class="footer">
        <!-- Task 8 -->
    </footer>

    <!-- Scroll animation script — Task 9 -->
</body>
</html>
```

- [ ] **Step 5: Verify nav renders correctly**

Open `http://localhost:8773/index.html` in the browser (the server from earlier should still be running — if not, start one with `python3 -m http.server -d /Users/adamlewis/Documents/pixobuild-site 8773 &`). Verify:
- Fixed nav at top with blur backdrop
- Logo + PixoBuild text on left
- Features, How It Works links + Download button on right
- Dark background visible behind nav

- [ ] **Step 6: Commit**

```bash
git add .gitignore index.html style.css
git commit -m "feat: foundation — CSS design system, nav, HTML scaffold"
```

---

### Task 2: Section 1 — Cinematic Hero

**Files:**
- Modify: `index.html` (replace `<!-- Task 2 -->` inside `#hero`)
- Modify: `style.css` (add hero styles and animations)

**Context:** The hero is the first impression. It needs a two-column layout with copy on the left and an animated phone mockup on the right. The phone shows a stylized scanning interface with bricks assembling. Background has a dot-grid pattern and glow orbs. **Invoke `frontend-design` skill for this task** — the hero must be visually striking, not generic.

- [ ] **Step 1: Add hero HTML**

Replace the `<!-- Task 2 -->` comment inside `<section id="hero" class="hero">` with:

```html
<div class="hero-bg"></div>
<div class="container hero-inner">
    <div class="hero-content">
        <div class="hero-badge">COMING SOON TO IOS</div>
        <h1>Snap a Photo.<br><span class="text-gradient">Build It Brick</span><br>by Brick.</h1>
        <p class="hero-subtitle">Turn any real-world object into step-by-step building brick instructions with AI-powered 3D scanning.</p>
        <div class="hero-actions">
            <a href="#download" class="btn btn-lg">Download for iOS</a>
            <a href="#how-it-works" class="btn btn-lg btn-ghost">See How It Works ↓</a>
        </div>
    </div>
    <div class="hero-visual">
        <div class="hero-phone">
            <div class="phone-glow"></div>
            <div class="phone-frame">
                <div class="phone-screen">
                    <!-- SWAP-READY: Replace contents with <img src="screenshot.png" alt="PixoBuild App"> -->
                    <div class="phone-status-bar">
                        <span>9:41</span>
                        <span>●●●</span>
                    </div>
                    <div class="phone-app-header">Scan Object</div>
                    <div class="phone-viewfinder">
                        <div class="brick-grid">
                            <div class="brick" style="--brick-color: #ef4444; --delay: 0.1s;"></div>
                            <div class="brick" style="--brick-color: #ef4444; --delay: 0.2s;"></div>
                            <div class="brick" style="--brick-color: #f59e0b; --delay: 0.3s;"></div>
                            <div class="brick" style="--brick-color: #f59e0b; --delay: 0.15s;"></div>
                            <div class="brick" style="--brick-color: #3b82f6; --delay: 0.4s;"></div>
                            <div class="brick" style="--brick-color: #22c55e; --delay: 0.25s;"></div>
                            <div class="brick" style="--brick-color: #22c55e; --delay: 0.5s;"></div>
                            <div class="brick" style="--brick-color: #3b82f6; --delay: 0.35s;"></div>
                            <div class="brick" style="--brick-color: #8b5cf6; --delay: 0.45s;"></div>
                            <div class="brick" style="--brick-color: #8b5cf6; --delay: 0.55s;"></div>
                            <div class="brick" style="--brick-color: #ef4444; --delay: 0.6s;"></div>
                            <div class="brick" style="--brick-color: #f59e0b; --delay: 0.3s;"></div>
                            <div class="brick" style="--brick-color: #3b82f6; --delay: 0.7s;"></div>
                            <div class="brick" style="--brick-color: #22c55e; --delay: 0.5s;"></div>
                            <div class="brick" style="--brick-color: #8b5cf6; --delay: 0.65s;"></div>
                            <div class="brick" style="--brick-color: #ef4444; --delay: 0.4s;"></div>
                            <div class="brick" style="--brick-color: #22c55e; --delay: 0.75s;"></div>
                            <div class="brick" style="--brick-color: #f59e0b; --delay: 0.55s;"></div>
                            <div class="brick" style="--brick-color: #3b82f6; --delay: 0.8s;"></div>
                            <div class="brick" style="--brick-color: #8b5cf6; --delay: 0.45s;"></div>
                        </div>
                        <div class="scan-line"></div>
                    </div>
                    <div class="phone-progress">
                        <div class="phone-progress-header">
                            <span>Processing...</span>
                            <span class="phone-progress-pct">73%</span>
                        </div>
                        <div class="phone-progress-track">
                            <div class="phone-progress-fill"></div>
                        </div>
                    </div>
                    <div class="phone-tab-bar">
                        <div class="tab-icon"></div>
                        <div class="tab-scan-btn"></div>
                        <div class="tab-icon"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Add hero CSS**

Add hero styles to `style.css`. This should include:
- `.hero` — padding, position relative
- `.hero-bg` — absolute positioned with dot-grid background pattern (CSS background-image with radial-gradient dots) masked with radial gradient fade, plus glow orbs using ::before and ::after pseudo-elements
- `.hero-inner` — two-column grid
- `.hero-badge` — small pill with blue border/bg
- `.hero h1` — large, 800 weight, tight leading
- `.hero-subtitle` — secondary color, max-width
- `.hero-actions` — flex row with gap
- Phone frame styles — rounded rectangle with border, shadow, inner screen
- `.brick-grid` — CSS grid of 5 columns
- `.brick` — individual brick with `--brick-color` custom property, fade-in animation using `--delay`
- `.scan-line` — absolute positioned cyan line with glow, `translateY` animation looping
- `.phone-progress-fill` — width animation from 0% to 73%
- `.phone-tab-bar` — flex row with center scan button (gradient, raised)

Include the `@keyframes` for:
- `brickFadeIn` — opacity 0 → 1, scale 0.5 → 1
- `scanSweep` — translateY(-100%) → translateY(300%)
- `progressFill` — width 0% → 73%

- [ ] **Step 3: Add hero responsive styles**

Add to `style.css` inside the `@media (max-width: 768px)` block:
- `.hero-inner` → single column, text centered
- `.hero-visual` → order: -1 (phone above text on mobile)
- `.phone-frame` → smaller dimensions
- `.hero h1` → smaller font size
- `.hero-actions` → flex-wrap, centered

- [ ] **Step 4: Verify hero in browser**

Reload `http://localhost:8773/index.html`. Verify:
- Two-column layout with copy left, phone right
- Gradient text on "Build It Brick"
- Pill badge visible above headline
- Phone mockup shows bricks fading in and scan line moving
- Progress bar animates
- Glow effect visible behind phone
- Resize browser to verify mobile layout (phone above text, centered)

- [ ] **Step 5: Commit**

```bash
git add index.html style.css
git commit -m "feat: cinematic hero with animated phone mockup"
```

---

### Task 3: Section 2 — Visual Demo Flow

**Files:**
- Modify: `index.html` (replace `<!-- Task 3 -->` inside `#how-it-works`)
- Modify: `style.css` (add demo flow styles)

**Context:** Three steps in a zigzag layout with phone mockups and visual connectors. Each step has its own color accent. **Invoke `frontend-design` skill** for compelling step visuals.

- [ ] **Step 1: Add demo flow HTML**

Replace the `<!-- Task 3 -->` comment inside `<section id="how-it-works" class="demo-flow">` with the full section content:

```html
<div class="container">
    <h2 class="section-title animate-on-scroll">From Real World to Brick World</h2>
    <p class="section-subtitle animate-on-scroll">Three steps. One app. Infinite creations.</p>

    <div class="demo-steps">
        <!-- Step 1: Capture -->
        <div class="demo-step animate-on-scroll">
            <div class="demo-step-visual">
                <div class="phone-frame phone-frame-sm">
                    <div class="phone-screen">
                        <!-- SWAP-READY: Replace with <img src="capture-screenshot.png" alt="Capture screen"> -->
                        <div class="phone-status-bar"><span>9:41</span><span>●●●</span></div>
                        <div class="phone-app-header">Scan Object</div>
                        <div class="capture-viewfinder">
                            <div class="viewfinder-corner tl"></div>
                            <div class="viewfinder-corner tr"></div>
                            <div class="viewfinder-corner bl"></div>
                            <div class="viewfinder-corner br"></div>
                            <div class="viewfinder-object"></div>
                        </div>
                        <div class="capture-status">📸 Capturing 12 of 20 angles</div>
                    </div>
                </div>
            </div>
            <div class="demo-step-content">
                <span class="step-badge step-badge-blue">STEP 1</span>
                <h3>Capture Any Object</h3>
                <p>Point your iPhone camera at anything — a toy, a sculpture, a building. The guided capture mode shows you exactly which angles to photograph for the best 3D reconstruction.</p>
                <div class="step-features">
                    <span class="step-feature step-feature-blue">Guided angles</span>
                    <span class="step-feature step-feature-blue">Lighting tips</span>
                    <span class="step-feature step-feature-blue">Photo library import</span>
                </div>
            </div>
        </div>

        <div class="demo-connector demo-connector-blue-cyan"></div>

        <!-- Step 2: Process -->
        <div class="demo-step demo-step-reverse animate-on-scroll">
            <div class="demo-step-visual">
                <!-- SWAP-READY: Replace with <img src="process-visual.png" alt="Processing"> -->
                <div class="voxel-visual">
                    <div class="voxel-model">
                        <div class="voxel-grid">
                            <!-- 4 rows of bricks in isometric perspective -->
                            <div class="voxel-row">
                                <div class="voxel" style="--vc: #ef4444;"></div>
                                <div class="voxel" style="--vc: #ef4444;"></div>
                                <div class="voxel" style="--vc: #f59e0b;"></div>
                                <div class="voxel" style="--vc: #f59e0b;"></div>
                                <div class="voxel" style="--vc: #3b82f6;"></div>
                                <div class="voxel" style="--vc: #3b82f6;"></div>
                            </div>
                            <div class="voxel-row">
                                <div class="voxel" style="--vc: #22c55e;"></div>
                                <div class="voxel" style="--vc: #8b5cf6;"></div>
                                <div class="voxel" style="--vc: #8b5cf6;"></div>
                                <div class="voxel" style="--vc: #3b82f6;"></div>
                                <div class="voxel" style="--vc: #ef4444;"></div>
                                <div class="voxel" style="--vc: #22c55e;"></div>
                            </div>
                            <div class="voxel-row">
                                <div class="voxel" style="--vc: #f59e0b;"></div>
                                <div class="voxel" style="--vc: #3b82f6;"></div>
                                <div class="voxel" style="--vc: #22c55e;"></div>
                                <div class="voxel" style="--vc: #8b5cf6;"></div>
                                <div class="voxel" style="--vc: #f59e0b;"></div>
                                <div class="voxel" style="--vc: #ef4444;"></div>
                            </div>
                            <div class="voxel-row">
                                <div class="voxel" style="--vc: #3b82f6;"></div>
                                <div class="voxel" style="--vc: #ef4444;"></div>
                                <div class="voxel" style="--vc: #f59e0b;"></div>
                                <div class="voxel" style="--vc: #22c55e;"></div>
                                <div class="voxel" style="--vc: #8b5cf6;"></div>
                                <div class="voxel" style="--vc: #3b82f6;"></div>
                            </div>
                        </div>
                    </div>
                    <div class="voxel-label">Voxelized model — 847 bricks</div>
                </div>
            </div>
            <div class="demo-step-content">
                <span class="step-badge step-badge-cyan">STEP 2</span>
                <h3>AI-Powered Processing</h3>
                <p>Your photos become a 3D mesh, then our voxelization engine converts it into an optimized brick layout — with accurate colors, plate support, and consolidated pieces.</p>
                <div class="step-features">
                    <span class="step-feature step-feature-cyan">3D reconstruction</span>
                    <span class="step-feature step-feature-cyan">Smart voxelization</span>
                    <span class="step-feature step-feature-cyan">Color matching</span>
                </div>
            </div>
        </div>

        <div class="demo-connector demo-connector-cyan-purple"></div>

        <!-- Step 3: Build -->
        <div class="demo-step animate-on-scroll">
            <div class="demo-step-visual">
                <div class="phone-frame phone-frame-sm">
                    <div class="phone-screen">
                        <!-- SWAP-READY: Replace with <img src="build-screenshot.png" alt="Build screen"> -->
                        <div class="phone-status-bar"><span>9:41</span><span>●●●</span></div>
                        <div class="build-header">
                            <span>Step 14 of 32</span>
                            <span class="build-parts-link">Parts List</span>
                        </div>
                        <div class="build-viewport">
                            <div class="build-bricks">
                                <div class="build-brick placed" style="--bc: #3b82f6;"></div>
                                <div class="build-brick placed" style="--bc: #3b82f6;"></div>
                                <div class="build-brick placed" style="--bc: #ef4444;"></div>
                                <div class="build-brick placed" style="--bc: #ef4444;"></div>
                                <div class="build-brick ghost" style="--bc: #22c55e;"></div>
                                <div class="build-brick ghost" style="--bc: #22c55e;"></div>
                            </div>
                        </div>
                        <div class="build-progress-bar">
                            <div class="build-progress-fill"></div>
                        </div>
                        <div class="build-progress-labels">
                            <span>Step 14</span><span>Step 32</span>
                        </div>
                    </div>
                </div>
            </div>
            <div class="demo-step-content">
                <span class="step-badge step-badge-purple">STEP 3</span>
                <h3>Build Brick by Brick</h3>
                <p>Follow interactive 3D instructions right in the app. Rotate the model, zoom in on details, and navigate at your own pace. New bricks highlight as you progress through each step.</p>
                <div class="step-features">
                    <span class="step-feature step-feature-purple">3D rotation</span>
                    <span class="step-feature step-feature-purple">Step navigation</span>
                    <span class="step-feature step-feature-purple">Parts list</span>
                </div>
            </div>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Add demo flow CSS**

Add styles for:
- `.demo-flow` — padding, bg-secondary background
- `.demo-steps` — flex column
- `.demo-step` — two-column grid, gap, align-items center
- `.demo-step-reverse` — reverses grid column order (visual right, text left)
- `.demo-connector` — centered vertical gradient line between steps
- `.step-badge` — pill badges with color variants (blue, cyan, purple)
- `.step-features` — flex row of feature chips
- `.step-feature` — small dot-prefixed chip with color variants
- `.phone-frame-sm` — smaller phone frame for demo steps (200px × 400px)
- Capture viewfinder with corner brackets (`.viewfinder-corner` using borders)
- `.voxel-visual` — container for the isometric brick model
- `.voxel-grid` — CSS grid with perspective transform
- `.voxel` — individual brick using `--vc` custom property with box-shadow for depth
- `.voxel-model` — slow CSS rotation animation
- Build viewport with placed bricks (solid) and ghost bricks (dashed border, semi-transparent)
- Build progress bar

- [ ] **Step 3: Add demo flow responsive styles**

For mobile (< 768px):
- `.demo-step` and `.demo-step-reverse` → single column, visual above content
- `.demo-step-reverse` grid order resets (visual first)
- `.demo-step-content` → centered text
- `.demo-connector` → shorter height
- `.step-features` → wrap

- [ ] **Step 4: Verify in browser**

Reload and check:
- Three steps visible with zigzag layout
- Step 1 shows phone with viewfinder, Step 2 shows isometric bricks, Step 3 shows instruction viewer
- Gradient connectors between steps
- Color coding consistent (blue → cyan → purple)
- Mobile: all stacked, visuals on top

- [ ] **Step 5: Commit**

```bash
git add index.html style.css
git commit -m "feat: visual demo flow with zigzag layout and phone mockups"
```

---

### Task 4: Section 3 — Features Bento Grid

**Files:**
- Modify: `index.html` (replace `<!-- Task 4 -->` inside `#features`)
- Modify: `style.css` (add bento grid styles)

**Context:** Replace the old 6-equal-cards layout with a bento grid. Wide hero tile on top, two tiles per row below. Glassmorphism cards. **Invoke `frontend-design` skill** for the bento grid layout.

- [ ] **Step 1: Add features HTML**

Replace the `<!-- Task 4 -->` comment inside `<section id="features" class="features">` with:

```html
<div class="container">
    <h2 class="section-title animate-on-scroll">Everything You Need to Build</h2>
    <p class="section-subtitle animate-on-scroll">From photo to finished creation in minutes</p>

    <div class="bento-grid">
        <!-- Hero tile: full width -->
        <div class="bento-tile bento-wide animate-on-scroll stagger-1">
            <div class="bento-visual">
                <!-- SWAP-READY: Replace with <img src="pipeline.png" alt="From Camera to Bricks"> -->
                <div class="pipeline-visual">
                    <div class="pipeline-step">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" width="32" height="32">
                            <path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/>
                            <circle cx="12" cy="13" r="4"/>
                        </svg>
                        <span>Capture</span>
                    </div>
                    <div class="pipeline-arrow">→</div>
                    <div class="pipeline-step">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" width="32" height="32">
                            <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
                            <polyline points="3.27 6.96 12 12.01 20.73 6.96"/>
                            <line x1="12" y1="22.08" x2="12" y2="12"/>
                        </svg>
                        <span>Voxelize</span>
                    </div>
                    <div class="pipeline-arrow">→</div>
                    <div class="pipeline-step">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" width="32" height="32">
                            <rect x="2" y="3" width="20" height="14" rx="2" ry="2"/>
                            <path d="M8 21h8"/><path d="M12 17v4"/>
                        </svg>
                        <span>Build</span>
                    </div>
                </div>
            </div>
            <div class="bento-text">
                <h3>From Camera to Bricks</h3>
                <p>Our end-to-end pipeline captures your object in 3D, converts it to an optimized brick layout with accurate colors and plate support, and generates step-by-step instructions — all automatically.</p>
            </div>
        </div>

        <!-- Row 2 -->
        <div class="bento-tile animate-on-scroll stagger-2">
            <div class="bento-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="2" y="3" width="20" height="14" rx="2" ry="2"/>
                    <path d="M8 21h8"/><path d="M12 17v4"/>
                    <path d="M7 8l3 3-3 3"/><line x1="13" y1="14" x2="17" y2="14"/>
                </svg>
            </div>
            <h3>3D Instructions</h3>
            <p>Follow interactive step-by-step 3D instructions right in the app. Rotate, zoom, and navigate at your own pace.</p>
        </div>

        <div class="bento-tile animate-on-scroll stagger-3">
            <div class="bento-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M4 15s1-1 4-1 5 2 8 2 4-1 4-1V3s-1 1-4 1-5-2-8-2-4 1-4 1z"/>
                    <line x1="4" y1="22" x2="4" y2="15"/>
                </svg>
            </div>
            <h3>Parts List</h3>
            <p>Get a complete bill of materials with exact brick counts, colors, and sizes so you know exactly what you need before you start.</p>
        </div>

        <!-- Row 3 -->
        <div class="bento-tile animate-on-scroll stagger-4">
            <div class="bento-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="10"/>
                    <path d="M12 6v6l4 2"/>
                </svg>
            </div>
            <h3>Build Progress</h3>
            <p>Track where you left off and pick up right where you stopped. Your build progress is saved automatically.</p>
        </div>

        <div class="bento-tile animate-on-scroll stagger-5">
            <div class="bento-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M12 2L2 7l10 5 10-5-10-5z"/>
                    <path d="M2 17l10 5 10-5"/>
                    <path d="M2 12l10 5 10-5"/>
                </svg>
            </div>
            <h3>Complexity Levels</h3>
            <p>Choose Junior, Standard, or Master difficulty. Adjust the detail level to match your skill and brick collection.</p>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Add bento grid CSS**

Add styles for:
- `.bento-grid` — CSS grid with `grid-template-columns: repeat(2, 1fr)` and gap
- `.bento-wide` — `grid-column: 1 / -1` to span full width, flex row layout (visual left, text right)
- `.bento-tile` — glassmorphism card: `var(--glass-bg)` background, `backdrop-filter`, border, border-radius, padding, hover effects (translateY(-2px), border-color change, enhanced shadow)
- `.bento-visual` — visual area within wide tile
- `.pipeline-visual` — flex row of pipeline steps with arrows between
- `.pipeline-step` — centered icon + label
- `.pipeline-arrow` — gradient colored arrow
- `.bento-icon` — 48px icon container with blue glow background, matching the current feature-icon style but slightly larger
- Tile text styles (h3, p)

- [ ] **Step 3: Add responsive styles**

For mobile (< 768px):
- `.bento-grid` → single column
- `.bento-wide` → flex column (visual above text)
- `.pipeline-visual` → allow wrapping or shrink icons

- [ ] **Step 4: Verify and commit**

Verify bento grid renders correctly on desktop and mobile, then:

```bash
git add index.html style.css
git commit -m "feat: features bento grid with glassmorphism tiles"
```

---

### Task 5: Section 4 — Difficulty Levels

**Files:**
- Modify: `index.html` (replace `<!-- Task 5 -->` inside `#difficulty`)
- Modify: `style.css` (add difficulty styles)

**Context:** Three columns showing Junior/Standard/Master with visual brick grids of increasing density. **Invoke `frontend-design` skill.**

- [ ] **Step 1: Add difficulty HTML**

Replace `<!-- Task 5 -->` inside `<section id="difficulty" class="difficulty">`:

```html
<div class="container">
    <h2 class="section-title animate-on-scroll">Choose Your Challenge</h2>
    <p class="section-subtitle animate-on-scroll">Three difficulty levels for builders of all ages</p>

    <div class="difficulty-grid">
        <div class="difficulty-card animate-on-scroll stagger-1">
            <div class="difficulty-badge difficulty-badge-green">Junior</div>
            <div class="difficulty-visual difficulty-visual-green">
                <!-- SWAP-READY: Replace with <img src="junior-example.png" alt="Junior build"> -->
                <!-- Sparse 3x3 grid of large bricks, 6 colors -->
                <div class="difficulty-bricks difficulty-bricks-junior">
                    <div class="dbrick" style="--dc: #ef4444;"></div>
                    <div class="dbrick" style="--dc: #3b82f6;"></div>
                    <div class="dbrick" style="--dc: #22c55e;"></div>
                    <div class="dbrick" style="--dc: #f59e0b;"></div>
                    <div class="dbrick" style="--dc: #ef4444;"></div>
                    <div class="dbrick" style="--dc: #3b82f6;"></div>
                    <div class="dbrick" style="--dc: #22c55e;"></div>
                    <div class="dbrick" style="--dc: #f59e0b;"></div>
                    <div class="dbrick" style="--dc: #ef4444;"></div>
                </div>
            </div>
            <div class="difficulty-stats">
                <div class="stat"><span class="stat-value">50–100</span><span class="stat-label">bricks</span></div>
                <div class="stat"><span class="stat-value">6</span><span class="stat-label">colors</span></div>
                <div class="stat"><span class="stat-value">Large</span><span class="stat-label">bricks only</span></div>
            </div>
            <p class="difficulty-desc">Perfect for young builders. Simple shapes, big bricks, fast builds.</p>
        </div>

        <div class="difficulty-card difficulty-card-featured animate-on-scroll stagger-2">
            <div class="difficulty-badge difficulty-badge-blue">Standard</div>
            <div class="difficulty-visual difficulty-visual-blue">
                <!-- SWAP-READY: Replace with <img src="standard-example.png" alt="Standard build"> -->
                <!-- Denser 5x5 grid, 20 colors -->
                <div class="difficulty-bricks difficulty-bricks-standard">
                    <div class="dbrick" style="--dc: #ef4444;"></div>
                    <div class="dbrick" style="--dc: #f59e0b;"></div>
                    <div class="dbrick" style="--dc: #22c55e;"></div>
                    <div class="dbrick" style="--dc: #3b82f6;"></div>
                    <div class="dbrick" style="--dc: #8b5cf6;"></div>
                    <div class="dbrick" style="--dc: #ec4899;"></div>
                    <div class="dbrick" style="--dc: #14b8a6;"></div>
                    <div class="dbrick" style="--dc: #f97316;"></div>
                    <div class="dbrick" style="--dc: #6366f1;"></div>
                    <div class="dbrick" style="--dc: #84cc16;"></div>
                    <div class="dbrick" style="--dc: #06b6d4;"></div>
                    <div class="dbrick" style="--dc: #e11d48;"></div>
                    <div class="dbrick" style="--dc: #a855f7;"></div>
                    <div class="dbrick" style="--dc: #22c55e;"></div>
                    <div class="dbrick" style="--dc: #3b82f6;"></div>
                    <div class="dbrick" style="--dc: #f59e0b;"></div>
                    <div class="dbrick" style="--dc: #ef4444;"></div>
                    <div class="dbrick" style="--dc: #8b5cf6;"></div>
                    <div class="dbrick" style="--dc: #14b8a6;"></div>
                    <div class="dbrick" style="--dc: #ec4899;"></div>
                    <div class="dbrick" style="--dc: #6366f1;"></div>
                    <div class="dbrick" style="--dc: #84cc16;"></div>
                    <div class="dbrick" style="--dc: #f97316;"></div>
                    <div class="dbrick" style="--dc: #06b6d4;"></div>
                    <div class="dbrick" style="--dc: #e11d48;"></div>
                </div>
            </div>
            <div class="difficulty-stats">
                <div class="stat"><span class="stat-value">200–500</span><span class="stat-label">bricks</span></div>
                <div class="stat"><span class="stat-value">20</span><span class="stat-label">colors</span></div>
                <div class="stat"><span class="stat-value">Standard</span><span class="stat-label">brick set</span></div>
            </div>
            <p class="difficulty-desc">The sweet spot for most builds. Great detail with a manageable brick count.</p>
        </div>

        <div class="difficulty-card animate-on-scroll stagger-3">
            <div class="difficulty-badge difficulty-badge-purple">Master</div>
            <div class="difficulty-visual difficulty-visual-purple">
                <!-- SWAP-READY: Replace with <img src="master-example.png" alt="Master build"> -->
                <!-- Dense 7x7 grid, full palette including plates -->
                <div class="difficulty-bricks difficulty-bricks-master">
                    <div class="dbrick" style="--dc: #ef4444;"></div>
                    <div class="dbrick" style="--dc: #f59e0b;"></div>
                    <div class="dbrick" style="--dc: #22c55e;"></div>
                    <div class="dbrick" style="--dc: #3b82f6;"></div>
                    <div class="dbrick" style="--dc: #8b5cf6;"></div>
                    <div class="dbrick" style="--dc: #ec4899;"></div>
                    <div class="dbrick" style="--dc: #14b8a6;"></div>
                    <div class="dbrick" style="--dc: #f97316;"></div>
                    <div class="dbrick" style="--dc: #6366f1;"></div>
                    <div class="dbrick" style="--dc: #84cc16;"></div>
                    <div class="dbrick" style="--dc: #06b6d4;"></div>
                    <div class="dbrick" style="--dc: #e11d48;"></div>
                    <div class="dbrick" style="--dc: #a855f7;"></div>
                    <div class="dbrick" style="--dc: #d946ef;"></div>
                    <div class="dbrick" style="--dc: #0ea5e9;"></div>
                    <div class="dbrick" style="--dc: #10b981;"></div>
                    <div class="dbrick" style="--dc: #f43f5e;"></div>
                    <div class="dbrick" style="--dc: #eab308;"></div>
                    <div class="dbrick" style="--dc: #2563eb;"></div>
                    <div class="dbrick" style="--dc: #7c3aed;"></div>
                    <div class="dbrick" style="--dc: #db2777;"></div>
                    <div class="dbrick" style="--dc: #059669;"></div>
                    <div class="dbrick" style="--dc: #ea580c;"></div>
                    <div class="dbrick" style="--dc: #4f46e5;"></div>
                    <div class="dbrick" style="--dc: #65a30d;"></div>
                    <div class="dbrick" style="--dc: #0891b2;"></div>
                    <div class="dbrick" style="--dc: #be123c;"></div>
                    <div class="dbrick" style="--dc: #9333ea;"></div>
                    <div class="dbrick" style="--dc: #c026d3;"></div>
                    <div class="dbrick" style="--dc: #0284c7;"></div>
                    <div class="dbrick" style="--dc: #047857;"></div>
                    <div class="dbrick" style="--dc: #c2410c;"></div>
                    <div class="dbrick" style="--dc: #3730a3;"></div>
                    <div class="dbrick" style="--dc: #4d7c0f;"></div>
                    <div class="dbrick" style="--dc: #155e75;"></div>
                    <div class="dbrick" style="--dc: #9f1239;"></div>
                    <div class="dbrick" style="--dc: #7e22ce;"></div>
                    <div class="dbrick" style="--dc: #a21caf;"></div>
                    <div class="dbrick" style="--dc: #0369a1;"></div>
                    <div class="dbrick" style="--dc: #15803d;"></div>
                    <div class="dbrick" style="--dc: #9a3412;"></div>
                    <div class="dbrick" style="--dc: #312e81;"></div>
                    <div class="dbrick" style="--dc: #3f6212;"></div>
                    <div class="dbrick" style="--dc: #164e63;"></div>
                    <div class="dbrick" style="--dc: #881337;"></div>
                    <div class="dbrick" style="--dc: #6b21a8;"></div>
                    <div class="dbrick" style="--dc: #86198f;"></div>
                    <div class="dbrick" style="--dc: #075985;"></div>
                    <div class="dbrick" style="--dc: #166534;"></div>
                </div>
            </div>
            <div class="difficulty-stats">
                <div class="stat"><span class="stat-value">500–2000+</span><span class="stat-label">bricks</span></div>
                <div class="stat"><span class="stat-value">Full</span><span class="stat-label">palette</span></div>
                <div class="stat"><span class="stat-value">All types</span><span class="stat-label">incl. plates</span></div>
            </div>
            <p class="difficulty-desc">Maximum detail for experienced builders. Every nuance captured in brick form.</p>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Add difficulty CSS**

Add styles for:
- `.difficulty` — padding, background
- `.difficulty-grid` — 3-column CSS grid
- `.difficulty-card` — glassmorphism card with rounded corners, padding
- `.difficulty-card-featured` — slightly larger, glowing blue border, subtle scale(1.02)
- `.difficulty-badge` — pill badge with color variants (green, blue, purple)
- `.difficulty-visual` — fixed aspect ratio container with subtle glow matching level color
- `.difficulty-bricks-junior` — 3×3 CSS grid of larger bricks
- `.difficulty-bricks-standard` — 5×5 CSS grid of medium bricks
- `.difficulty-bricks-master` — 7×7 CSS grid of small, dense bricks
- `.dbrick` — brick element using `--dc` custom property
- `.difficulty-stats` — flex row of stat items
- `.stat-value` — large bold number, `.stat-label` — small muted text

- [ ] **Step 3: Add responsive styles**

For mobile (< 768px):
- `.difficulty-grid` → single column
- `.difficulty-card-featured` → no extra scale
- Cards stack vertically

- [ ] **Step 4: Verify and commit**

```bash
git add index.html style.css
git commit -m "feat: difficulty levels section with visual complexity comparison"
```

---

### Task 6: Section 5 — Use Cases Gallery

**Files:**
- Modify: `index.html` (replace `<!-- Task 6 -->` inside `#use-cases`)
- Modify: `style.css` (add use cases styles)

**Context:** Grid of 6 category cards with placeholder gradient visuals. **Invoke `frontend-design` skill.**

- [ ] **Step 1: Add use cases HTML**

Replace `<!-- Task 6 -->` inside `<section id="use-cases" class="use-cases">`:

```html
<div class="container">
    <h2 class="section-title animate-on-scroll">What Will You Build?</h2>
    <p class="section-subtitle animate-on-scroll">Turn anything into building brick instructions</p>

    <div class="use-cases-grid">
        <div class="use-case-card animate-on-scroll stagger-1">
            <div class="use-case-visual" style="--uc-gradient: linear-gradient(135deg, #ef4444, #f59e0b);">
                <!-- SWAP-READY: Replace with <img src="use-case-toys.jpg" alt="Toys & Figurines"> -->
            </div>
            <div class="use-case-overlay">
                <h3>Toys & Figurines</h3>
                <p>Turn your favorite action figures and collectibles into buildable sets</p>
            </div>
        </div>

        <div class="use-case-card animate-on-scroll stagger-2">
            <div class="use-case-visual" style="--uc-gradient: linear-gradient(135deg, #3b82f6, #8b5cf6);">
                <!-- SWAP-READY: Replace with <img src="use-case-buildings.jpg" alt="Buildings"> -->
            </div>
            <div class="use-case-overlay">
                <h3>Buildings & Architecture</h3>
                <p>Recreate landmarks, your home, or dream structures</p>
            </div>
        </div>

        <div class="use-case-card animate-on-scroll stagger-3">
            <div class="use-case-visual" style="--uc-gradient: linear-gradient(135deg, #22c55e, #22d3ee);">
                <!-- SWAP-READY: Replace with <img src="use-case-portraits.jpg" alt="Portraits"> -->
            </div>
            <div class="use-case-overlay">
                <h3>Portraits & Faces</h3>
                <p>Build a brick portrait of anyone — the perfect custom gift</p>
            </div>
        </div>

        <div class="use-case-card animate-on-scroll stagger-4">
            <div class="use-case-visual" style="--uc-gradient: linear-gradient(135deg, #f59e0b, #ec4899);">
                <!-- SWAP-READY: Replace with <img src="use-case-vehicles.jpg" alt="Vehicles"> -->
            </div>
            <div class="use-case-overlay">
                <h3>Vehicles & Machines</h3>
                <p>Cars, planes, robots — if it exists, you can build it</p>
            </div>
        </div>

        <div class="use-case-card animate-on-scroll stagger-5">
            <div class="use-case-visual" style="--uc-gradient: linear-gradient(135deg, #8b5cf6, #ec4899);">
                <!-- SWAP-READY: Replace with <img src="use-case-sculptures.jpg" alt="Sculptures"> -->
            </div>
            <div class="use-case-overlay">
                <h3>Sculptures & Art</h3>
                <p>Transform 3D art and sculptures into brick masterpieces</p>
            </div>
        </div>

        <div class="use-case-card animate-on-scroll stagger-6">
            <div class="use-case-visual" style="--uc-gradient: linear-gradient(135deg, #22d3ee, #3b82f6);">
                <!-- SWAP-READY: Replace with <img src="use-case-custom.jpg" alt="Custom"> -->
            </div>
            <div class="use-case-overlay">
                <h3>Custom Creations</h3>
                <p>If you can photograph it, you can build it in bricks</p>
            </div>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Add use cases CSS**

Add styles for:
- `.use-cases` — padding
- `.use-cases-grid` — 3-column CSS grid (or 2×3)
- `.use-case-card` — relative positioned, rounded corners, overflow hidden, aspect-ratio: 4/3, cursor pointer
- `.use-case-visual` — absolute fill, background using `--uc-gradient` custom property. When a real image is swapped in, the gradient becomes a fallback.
- `.use-case-overlay` — absolute bottom, gradient from transparent to dark, padding, text
- Hover: card scales slightly (1.03), shadow deepens, overlay slides up slightly

- [ ] **Step 3: Add responsive styles**

For mobile (< 768px): 2-column grid
For small mobile (< 480px): single column

- [ ] **Step 4: Verify and commit**

```bash
git add index.html style.css
git commit -m "feat: use cases gallery with gradient placeholder cards"
```

---

### Task 7: Section 6 — Coming Soon Teaser

**Files:**
- Modify: `index.html` (replace `<!-- Task 7 -->` inside `#coming-soon`)
- Modify: `style.css` (add coming soon styles)

**Context:** Three muted glassmorphism cards teasing future features. **Invoke `frontend-design` skill.**

- [ ] **Step 1: Add coming soon HTML**

Replace `<!-- Task 7 -->` inside `<section id="coming-soon" class="coming-soon">`:

```html
<div class="container">
    <h2 class="section-title animate-on-scroll">What's Next</h2>
    <p class="section-subtitle animate-on-scroll">Exciting features on the roadmap</p>

    <div class="coming-soon-grid">
        <div class="coming-soon-card animate-on-scroll stagger-1">
            <div class="coming-soon-badge">COMING SOON</div>
            <div class="coming-soon-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"/>
                    <path d="M2 12h20"/>
                    <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/>
                </svg>
            </div>
            <h3>AR Build Guidance</h3>
            <p>Hold your phone over your build. See exactly where each brick goes with augmented reality overlays.</p>
        </div>

        <div class="coming-soon-card animate-on-scroll stagger-2">
            <div class="coming-soon-badge">COMING SOON</div>
            <div class="coming-soon-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
                </svg>
            </div>
            <h3>AI Architect</h3>
            <p>Tell it what to change. "Add a tower." "Make it red." Edit your brick models with natural language.</p>
        </div>

        <div class="coming-soon-card animate-on-scroll stagger-3">
            <div class="coming-soon-badge">COMING SOON</div>
            <div class="coming-soon-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
                    <circle cx="8.5" cy="8.5" r="1.5"/>
                    <polyline points="21 15 16 10 5 21"/>
                </svg>
            </div>
            <h3>2D Image to Bricks</h3>
            <p>Just one photo. No scanning needed. AI estimates depth and generates brick instructions from a single image.</p>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Add coming soon CSS**

Add styles for:
- `.coming-soon` — padding, bg-secondary
- `.coming-soon-grid` — 3-column CSS grid
- `.coming-soon-card` — glassmorphism card with dashed border (1px dashed), slightly muted opacity (0.85), padding
- `.coming-soon-badge` — small pill, muted colors (text-muted bg, subtle border)
- `.coming-soon-icon` — icon container, muted color
- Hover: card brightens to full opacity, border becomes solid

- [ ] **Step 3: Add responsive styles**

For mobile (< 768px): single column stack

- [ ] **Step 4: Verify and commit**

```bash
git add index.html style.css
git commit -m "feat: coming soon teaser section with roadmap features"
```

---

### Task 8: Section 7 — Download CTA + Footer

**Files:**
- Modify: `index.html` (replace `<!-- Task 8 -->` in both `#download` and `<footer>`)
- Modify: `style.css` (add CTA and footer styles)

**Context:** Bold download CTA with glow effect, plus footer with all required legal content. **Invoke `frontend-design` skill.**

- [ ] **Step 1: Add CTA and footer HTML**

Replace `<!-- Task 8 -->` inside `<section id="download" class="download">`:

```html
<div class="download-glow"></div>
<div class="container download-inner">
    <h2>Ready to Start Building?</h2>
    <p>Download PixoBuild and turn the world around you into building brick creations.</p>
    <div class="download-actions">
        <!-- Replace # with App Store link when available -->
        <a href="#" class="app-store-badge" aria-label="Download on the App Store">
            <svg viewBox="0 0 120 40" xmlns="http://www.w3.org/2000/svg">
                <rect width="120" height="40" rx="6" fill="#000"/>
                <text x="60" y="15" text-anchor="middle" fill="#fff" font-size="7" font-family="system-ui, -apple-system, sans-serif">Download on the</text>
                <text x="60" y="28" text-anchor="middle" fill="#fff" font-size="13" font-weight="600" font-family="system-ui, -apple-system, sans-serif">App Store</text>
            </svg>
        </a>
        <p class="download-note">Coming soon to the App Store</p>
    </div>
</div>
```

Replace `<!-- Task 8 -->` inside `<footer class="footer">`:

```html
<div class="container footer-inner">
    <div class="footer-brand">
        <img src="logo.png" alt="PixoBuild" class="footer-logo">
        <p class="footer-tagline">Turn photos into building brick instructions.</p>
    </div>
    <div class="footer-links">
        <div class="footer-col">
            <h4>Legal</h4>
            <a href="privacy.html">Privacy Policy</a>
            <a href="terms.html">Terms of Use</a>
        </div>
        <div class="footer-col">
            <h4>Contact</h4>
            <a href="mailto:support@pixobuild.com">support@pixobuild.com</a>
        </div>
    </div>
    <div class="footer-bottom">
        <p>&copy; 2026 Adam Lewis. All rights reserved.</p>
        <p class="footer-disclaimer">LEGO&reg; is a trademark of the LEGO Group of companies which does not sponsor, authorize or endorse this app. This application is not affiliated with, authorized by, sponsored by, or endorsed by The LEGO Group.</p>
        <p class="footer-attribution">Uses the <a href="https://www.ldraw.org" target="_blank" rel="noopener">LDraw Parts Library</a>.</p>
    </div>
</div>
```

- [ ] **Step 2: Add CTA and footer CSS**

Add styles for:
- `.download` — padding, text-align center, position relative
- `.download-glow` — absolute positioned radial gradient glow (blue) behind the CTA, centered
- `.download-inner h2` — large bold heading
- `.download-inner p` — secondary color, max-width centered
- `.download-actions` — flex column centered
- `.app-store-badge` — hover scale effect
- `.download-note` — muted, small text
- Footer styles: same structure as current site but using new CSS variables
- `.footer` — padding, bg-secondary, border-top
- `.footer-inner` — 2-column grid
- `.footer-logo` — 40px rounded
- All footer text, link, and disclaimer styles

- [ ] **Step 3: Add responsive styles**

Mobile footer: single column, centered

- [ ] **Step 4: Verify and commit**

```bash
git add index.html style.css
git commit -m "feat: download CTA with glow effect and footer"
```

---

### Task 9: Scroll Animations + Final Polish

**Files:**
- Modify: `index.html` (add script block at end of body)
- Modify: `style.css` (any final adjustments)

**Context:** Add the IntersectionObserver script for scroll-triggered animations. Final cross-browser and responsive checks.

- [ ] **Step 1: Add IntersectionObserver script**

Add before the closing `</body>` tag in `index.html`:

```html
<script>
    // Scroll-triggered animations
    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
            }
        });
    }, {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
    });

    document.querySelectorAll('.animate-on-scroll').forEach(el => {
        observer.observe(el);
    });
</script>
```

- [ ] **Step 2: Add mobile nav responsive styles**

Ensure the mobile nav hides text links and only shows the Download button:

```css
@media (max-width: 768px) {
    .nav-links a:not(.btn) {
        display: none;
    }
}
```

- [ ] **Step 3: Full page visual verification**

Open `http://localhost:8773/index.html` and verify:
- All 7 sections render correctly
- Scroll animations trigger as sections come into view
- Stagger delays create a cascading reveal effect
- Phone mockup animations play (bricks, scan line, progress bar)
- All hover effects work (cards, buttons, links)
- Footer has all required legal text
- Test at 375px width (mobile), 768px (tablet), and full desktop
- Check that `prefers-reduced-motion` disables animations (can test via browser dev tools)

- [ ] **Step 4: Commit**

```bash
git add index.html style.css
git commit -m "feat: scroll animations and final responsive polish"
```

---

### Task 10: Add .superpowers to .gitignore and Final Cleanup

**Files:**
- Modify: `.gitignore`

**Context:** Ensure the brainstorming session files don't get committed. Clean up any leftover placeholder comments.

- [ ] **Step 1: Verify .gitignore exists and contains .superpowers/**

Check `.gitignore` has the entry (should already exist from Task 1). If the `images/` directory is still empty, consider removing it or adding a `.gitkeep`.

- [ ] **Step 2: Run final git status and commit any remaining changes**

```bash
git status
git add -A
git commit -m "chore: cleanup and gitignore"
```

- [ ] **Step 3: Full page screenshot for review**

Take a full-page screenshot using the browser and share with the user for review.
