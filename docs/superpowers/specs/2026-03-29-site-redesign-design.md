# PixoBuild Website Redesign — Design Spec

## Goal

Redesign pixobuild.com from a basic MVP landing page into an immersive showcase that visually demonstrates the app's capabilities and builds pre-launch excitement. The app is not yet on the App Store.

## Design Direction

- **Approach:** Immersive Showcase — restructured around visual storytelling with new sections highlighting PixoBuild's unique differentiators
- **Theme:** Dark mode with blue/cyan accents — same DNA as the iOS app, elevated significantly
- **Key qualities:** Responsive (mobile-first), scroll-triggered animations, glassmorphism, gradient borders, glow effects, CSS-only animations, swap-ready image containers for future real screenshots

## Color Palette (matching app)

| Token              | Value                          |
|--------------------|--------------------------------|
| bg-primary         | #0f1119                        |
| bg-secondary       | #1a1d29                        |
| bg-card            | #1e2233                        |
| bg-card-hover      | #252a3d                        |
| text-primary       | #f0f2f8                        |
| text-secondary     | #9ca3b8                        |
| text-muted         | #6b7280                        |
| accent-blue        | #3b82f6                        |
| accent-cyan        | #22d3ee                        |
| accent-purple      | #8b5cf6                        |
| border-color       | rgba(255, 255, 255, 0.08)      |

## Typography

- Font: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif
- Headlines: 800 weight, tight letter-spacing (-0.02em to -0.03em), large sizes
- Body: 400-500 weight, 1.6 line-height, secondary color
- Gradient text on key headline phrases (blue → cyan)

## Site Structure (7 Sections)

### Section 1: Cinematic Hero

**Purpose:** First impression — sets the tone immediately.

**Layout:** Two-column grid. Left: copy + CTAs. Right: phone mockup.

**Content:**
- "COMING SOON TO IOS" pill badge above headline
- Headline: "Snap a Photo. Build It Brick by Brick." with gradient on "Build It Brick"
- Subtitle: "Turn any real-world object into step-by-step building brick instructions with AI-powered 3D scanning."
- Primary CTA: "Download for iOS" (solid blue button, links to #download section — will link to App Store when available)
- Secondary CTA: "See How It Works ↓" (ghost button, smooth-scrolls to Section 2)

**Phone mockup:** Stylized scanning interface showing colorful bricks assembling in a grid with a cyan scanning line sweeping across and a progress bar filling. Glow effect behind the phone.

**Background:** Subtle dot-grid pattern fading to edges with soft blue and cyan radial glow orbs.

**Animations:**
- Bricks fade in one-by-one (CSS keyframes, staggered delays)
- Scanning line sweeps continuously (CSS translateY animation)
- Progress bar fills on load (CSS width transition)
- Entire section fades in on page load

**Mobile:** Stacks vertically — phone mockup above the copy. Smaller phone frame. Centered text and CTAs.

**Swap-ready:** Phone screen content is an isolated container. Replace inner HTML with a `<img>` tag pointing to a real screenshot.

### Section 2: Visual Demo Flow

**Purpose:** Show the 3-step Capture → Process → Build journey visually, not just with icons and text.

**Layout:** Alternating left-right (zigzag) pattern with gradient vertical connectors between steps.

**Color coding:** Step 1 = blue, Step 2 = cyan, Step 3 = purple. Connectors gradient between adjacent step colors.

**Step 1 — Capture Any Object:**
- Phone mockup showing camera viewfinder with corner bracket overlays and angle counter ("Capturing 12 of 20 angles")
- Description text with feature bullets: Guided angles, Lighting tips, Photo library import

**Step 2 — AI-Powered Processing:**
- Standalone isometric brick model visual (not in a phone — processing happens in the cloud)
- Shows voxelized bricks in 3D perspective with depth shadows and a "847 bricks" label
- Description with bullets: 3D reconstruction, Smart voxelization, Color matching

**Step 3 — Build Brick by Brick:**
- Phone mockup showing 3D instruction viewer with step progress slider ("Step 14 of 32")
- Current-step bricks highlighted, next-placement bricks shown as dashed outlines
- Description with bullets: 3D rotation, Step navigation, Parts list

**Animations:**
- Steps fade in on scroll (IntersectionObserver or CSS scroll-driven)
- Phone screens have subtle parallax on scroll
- Voxel model in Step 2 slowly rotates via CSS transform animation

**Mobile:** All steps stack vertically with visual above description. Connectors become shorter. Phone mockups scale down.

**Swap-ready:** Each phone screen and the voxel visual are isolated containers.

### Section 3: Features Showcase

**Purpose:** Highlight the 6 key features in a more visually engaging way than equal-size cards.

**Layout:** Bento grid — varied tile sizes creating visual hierarchy.
- Row 1: Wide hero tile spanning full width — "Scan & Capture + Smart Voxelization" (the core pipeline, shown as one connected story)
- Row 2: Two equal tiles side by side — "3D Instructions" | "Parts List"
- Row 3: Two equal tiles side by side — "Build Progress" | "Complexity Levels"

**Tile design:**
- Each tile has a visual illustration area (left or top) and text area (right or bottom)
- Visual areas are swap-ready containers with placeholder illustrations
- Glassmorphism card style: semi-transparent background, subtle border, blur backdrop
- Gradient border on hover (blue → cyan)
- Slight upward transform on hover with enhanced shadow

**Content per tile:**
- Scan & Capture + Voxelization (wide): "From Camera to Bricks" — shows the pipeline as a visual flow
- 3D Instructions: Interactive step-by-step viewer with rotation and zoom
- Parts List: Complete bill of materials with brick counts, colors, and sizes
- Build Progress: Pick up where you left off — progress saved automatically
- Complexity Levels: Junior, Standard, or Master — adjust detail to your skill level

**Animations:** Tiles stagger-fade-in on scroll.

**Mobile:** All tiles stack to full width. Hero tile image above text.

### Section 4: Difficulty Levels

**Purpose:** Showcase the Junior / Standard / Master system — a unique differentiator.

**Layout:** Three columns, each representing a difficulty level.

**Each column contains:**
- Level name with badge styling (Junior = green, Standard = blue, Master = purple)
- A visual representation of the same object at that complexity level (placeholder now — will show same object with different brick counts/detail)
- Key stats: approximate brick count, color palette size, brick types used
- A brief description of who it's for

**Level details:**
- **Junior:** ~50-100 bricks, 6 colors, large bricks only. "Perfect for young builders"
- **Standard:** ~200-500 bricks, 20 colors, standard bricks. "The sweet spot for most builds"
- **Master:** ~500-2000+ bricks, full palette, all brick types including plates. "Maximum detail for experienced builders"

**Design:** Cards have a top visual area showing a stylized brick grid at each complexity. The grid gets denser/more colorful as complexity increases. Subtle glow effect matching each level's color.

**Animations:** Cards fan in from below on scroll with staggered delays.

**Mobile:** Horizontal scroll carousel or stacked cards.

### Section 5: Use Cases Gallery

**Purpose:** Answer "what would I actually use this for?" with visual examples.

**Layout:** Grid of category cards (2x3 or 3x2 on desktop).

**Categories:**
- Toys & Figurines
- Buildings & Architecture
- Portraits & Faces
- Vehicles & Machines
- Sculptures & Art
- Custom Creations

**Card design:** Each card has a large visual area (placeholder gradient/pattern now, real example build photos later) with the category name and a short tagline overlaid at the bottom. Dark overlay gradient from bottom for text readability.

**Animations:** Cards scale slightly on hover with shadow enhancement. Stagger-fade-in on scroll.

**Mobile:** 2-column grid or single column.

### Section 6: Coming Soon Teaser

**Purpose:** Build excitement for upcoming features without overpromising.

**Layout:** Three cards in a row, each teasing a future feature.

**Cards:**
1. **AR Build Guidance** — "Hold your phone over your build. See exactly where each brick goes." Icon/illustration of a phone projecting a ghost overlay.
2. **AI Architect** — "Tell it what to change. 'Add a tower.' 'Make it red.'" Icon/illustration of a chat bubble with brick output.
3. **2D Image to Bricks** — "Just one photo. No scanning needed." Icon/illustration of a flat photo transforming into bricks.

**Design:** Glassmorphism cards with a subtle "COMING SOON" badge. Slightly muted compared to the main feature cards — present but not the focus. Decorative dotted border or dashed outline to communicate "not yet available."

**Animations:** Gentle fade-in on scroll.

**Mobile:** Stack vertically.

### Section 7: Download CTA + Footer

**CTA section:**
- Bold headline: "Ready to Start Building?"
- Subtitle: "Download PixoBuild and turn the world around you into building brick creations."
- App Store badge (linked when available) with "Coming soon to the App Store" note
- Background: Subtle radial glow behind the CTA

**Footer:**
- Logo + tagline
- Legal links: Privacy Policy, Terms of Use
- Contact: support@pixobuild.com
- LEGO trademark disclaimer (required)
- LDraw Parts Library attribution
- © 2026 Adam Lewis. All rights reserved.

**Mobile:** Stacked layout, centered text.

## Cross-Cutting Design Details

### Responsive Breakpoints
- Desktop: > 1024px (max-width container: 1100px)
- Tablet: 768px - 1024px
- Mobile: < 768px
- Small mobile: < 480px

### Animations Strategy
- All animations are CSS-only (keyframes + transitions)
- Scroll-triggered via IntersectionObserver with a small JS snippet
- Reduced motion: respect `prefers-reduced-motion` — disable all animations
- Performance: use `transform` and `opacity` only (GPU-composited properties)

### Glassmorphism Pattern
- Background: rgba(30, 34, 51, 0.6) with backdrop-filter: blur(20px)
- Border: 1px solid rgba(255, 255, 255, 0.08)
- Border on hover: rgba(59, 130, 246, 0.3)

### Swap-Ready Image Strategy
All visual containers (phone screens, feature illustrations, use case cards, difficulty level previews) follow this pattern:
- Container div with fixed aspect ratio
- Placeholder content (CSS illustrations, gradients, or inline SVG)
- A clear HTML comment marking where to insert a real `<img>` or `<picture>` tag
- Container handles overflow: hidden and border-radius

### Navigation
- Fixed top nav with blur backdrop (same as current)
- Links: Features, How It Works, Download
- Mobile: collapse non-essential links, show only Download button

### Files
- `index.html` — single page, all sections
- `style.css` — all styles including responsive and animations
- `privacy.html` — keep existing
- `terms.html` — keep existing
- No JavaScript frameworks. One small `<script>` block at end of body for IntersectionObserver scroll animations.

## Legal Requirements (unchanged)
- LEGO® trademark disclaimer visible in footer
- LDraw Parts Library attribution in footer
- Privacy Policy and Terms of Use linked from footer

## Out of Scope
- No email collection / notification signup backend
- No blog, docs, or multi-page expansion
- No JavaScript frameworks or build tools
- No real app screenshots (placeholder visuals for now)
