# Nori App — UI Styling Guide

## Overview

**Nori** is a Korean language learning app with an **Editorial Minimal** design aesthetic. The style is inspired by Korean editorial design, Naver Blog, and minimalist illustration apps. It prioritizes clarity, generous whitespace, and typographic hierarchy over decoration.

---

## Design Philosophy

- **Pure white background** — no gradients, no textures
- **Near-black typography** — bold, high-contrast, editorial
- **Single accent color** — soft rose (used sparingly for highlights only)
- **Generous whitespace** — let content breathe
- **No emoji** — use Lucide icons with `strokeWidth={1.5}` instead
- **Mobile-first** — max-width 480px container, safe area insets for iOS

---

## Color Palette (OKLCH)

| Token | Value | Usage |
|---|---|---|
| `--background` | `oklch(1 0 0)` | Pure white page background |
| `--foreground` | `oklch(0.12 0.01 20)` | Near-black text, borders, icons |
| `--primary` | `oklch(0.15 0.01 20)` | Black buttons, active states |
| `--primary-foreground` | `oklch(0.99 0 0)` | White text on black buttons |
| `--accent` | `oklch(0.82 0.08 10)` | Soft rose — use sparingly |
| `--accent-foreground` | `oklch(0.15 0.01 20)` | Dark text on rose accent |
| `--secondary` | `oklch(0.97 0.002 20)` | Very light grey backgrounds |
| `--muted` | `oklch(0.96 0.002 20)` | Muted section backgrounds |
| `--muted-foreground` | `oklch(0.52 0.01 20)` | Subdued labels, captions |
| `--border` | `oklch(0.88 0.005 20)` | Hairline borders |
| `--radius` | `0.75rem` | Base border radius |

---

## Typography

### Font Stack

```html
<!-- Pretendard (Korean/Latin primary) -->
<link href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard-dynamic-subset.min.css" rel="stylesheet" />

<!-- Noto Sans SC (Chinese characters) -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;700;900&display=swap" rel="stylesheet" />

<!-- Noto Sans KR (Korean fallback) -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700&display=swap" rel="stylesheet" />

<!-- Cormorant Garamond (Art/editorial accent — used for "Nori" logo text and decorative elements) -->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300;1,400&display=swap" rel="stylesheet" />
```

### Font Usage Rules

| Element | Font | Weight | Style |
|---|---|---|---|
| Body text | Pretendard, Noto Sans SC | 400 | Normal |
| Page titles (H1) | Pretendard | 900 (font-black) | Normal |
| Section subtitles | Pretendard | 700 (font-bold) | UPPERCASE, tracking-wide |
| Labels, captions | Pretendard | 700 | UPPERCASE, `text-[10px]`, `tracking-[0.2em]` |
| App logo "Nori" | Cormorant Garamond | 300 | Italic |
| Decorative accents | Cormorant Garamond | 300 | Italic |
| Input placeholders | System default | — | `opacity: 0.45`, `font-size: 0.875em` |

### Typography Scale

```
text-[9px]   — micro labels
text-[10px]  — uppercase section labels (tracking-[0.2em])
text-xs      — captions, timestamps
text-sm      — body text, descriptions
text-base    — standard text
text-xl      — card titles
text-2xl     — section headings
text-3xl     — page subtitles
text-4xl+    — hero numbers (stats)
text-5xl     — flashcard Korean word (font-black)
```

---

## Layout

### Container
```css
.container {
  width: 100%;
  max-width: 480px;
  margin: 0 auto;
  padding: 0 1.25rem;
}
```

### Page Structure
```
pt-14   — top padding (below status bar)
pb-24   — bottom padding (above bottom nav)
px-5    — horizontal padding
```

### Bottom Navigation
- Fixed at bottom, `h-16`
- Uses `env(safe-area-inset-bottom)` for iOS notch
- 5 tabs: 首页 / 课程 / 笔记 / 卡片 / 统计 + 设置
- Active tab: `text-foreground` + dot indicator below icon
- Inactive tab: `text-muted-foreground`

---

## Component Patterns

### Page Header
```tsx
<div className="mb-8">
  <p className="text-[10px] font-bold tracking-[0.2em] uppercase text-muted-foreground mb-1">
    SUBTITLE
  </p>
  <h1 className="text-3xl font-black text-foreground leading-tight">
    Page Title
  </h1>
</div>
```

### Cards
```tsx
// Standard card
<div className="border border-foreground/10 rounded-2xl p-4 bg-white">

// Active/selected card
<div className="border-2 border-foreground rounded-2xl p-4">

// Muted card
<div className="bg-muted rounded-2xl p-4">
```

### Buttons
```tsx
// Primary (black pill)
<button className="w-full bg-foreground text-background font-bold rounded-full py-3.5 text-sm">

// Secondary (outline)
<button className="border border-foreground/20 rounded-full px-4 py-2 text-sm font-bold">

// Icon button
<button className="p-2 text-muted-foreground hover:text-foreground transition-colors">
```

### Chip / Filter Pill
```tsx
// Active chip
<button className="px-3 py-1.5 rounded-full text-xs font-bold border-2 border-foreground bg-foreground text-background">

// Inactive chip
<button className="px-3 py-1.5 rounded-full text-xs font-bold border-2 border-foreground/15 text-muted-foreground">
```

### Tags / Badges
```tsx
<span className="text-[10px] font-bold border border-foreground/20 rounded-full px-2.5 py-0.5 text-muted-foreground">
  TAG
</span>
```

### Input Fields
```tsx
<Input className="rounded-xl border-foreground/15" />
// Placeholder: opacity 0.45, font-size 0.875em (via global CSS)
```

### Dividers
```tsx
<div className="border-t border-foreground/8" />       // hairline
<div className="border-t-2 border-foreground/15" />    // medium
```

---

## Icons

- Library: **Lucide React** (`lucide-react`)
- Default stroke width: `strokeWidth={1.5}` (thin, elegant)
- Size: `size={18}` for nav icons, `size={16}` for inline, `size={20}` for action buttons
- Color: `text-foreground` (active), `text-muted-foreground` (inactive)

---

## Stickers & Illustrations

The app uses hand-drawn doodle stickers for visual personality. See the companion skill **`nori-doodle-style`** for full details.

### App Sticker (Homepage + Stats)
- Reading figure sticker (Knulp-inspired)
- Cloudinary: `https://res.cloudinary.com/dncar4101/image/upload/korean-tracker/icons/nori-sticker.png`
- Used with `opacity: 0.35`, slight rotation

### Course Icons (5 options)
Stored at `https://res.cloudinary.com/dncar4101/image/upload/korean-tracker/stickers/course-icon-{name}.png`:
- `course-icon-rabbit` — 토끼
- `course-icon-star` — 별
- `course-icon-moon` — 달
- `course-icon-flower` — 꽃
- `course-icon-cat` — 고양이

Applied with `mix-blend-mode: multiply` to remove white background.

### Achievement Stickers (6 types)
Stored at `https://res.cloudinary.com/dncar4101/image/upload/korean-tracker/stickers/achievement-{name}.png`:
- `achievement-sprout` — First step
- `achievement-flame` — 1 week streak
- `achievement-moon` — 30 days
- `achievement-card` — 10 flashcards
- `achievement-book` — 10 mastered
- `achievement-rabbit` — 14 day streak

---

## Motion & Animation

- Use **Framer Motion** for card flip animations
- `transition={{ duration: 0.4, type: "spring", stiffness: 200, damping: 20 }}`
- Loading spinners: `animate-spin` with `border-t-foreground`
- Hover states: `transition-colors` (no scale transforms on mobile)

---

## iOS / Mobile Specifics

```html
<!-- Viewport with safe area -->
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="default" />
```

```css
/* Safe area padding */
.pb-safe { padding-bottom: max(1rem, env(safe-area-inset-bottom)); }
.bottom-nav { padding-bottom: max(0.5rem, env(safe-area-inset-bottom)); }

/* Language button safe area */
top: max(1rem, env(safe-area-inset-top))
```

---

## Dark Mode

Not currently implemented. The app is light-mode only. If adding dark mode:
- Background → `oklch(0.08 0.01 20)` (near-black)
- Foreground → `oklch(0.95 0 0)` (near-white)
- Keep the same accent rose color

---

## Internationalization

The app supports 3 languages: **中文 (zh)** / **English (en)** / **한국어 (ko)**

- Language stored in `localStorage` key `nori_lang`
- All UI strings in `/client/src/lib/i18n.ts`
- Pattern: `lang === "zh" ? "中文" : lang === "ko" ? "한국어" : "English"`

---

## Key Files

| File | Purpose |
|---|---|
| `client/src/index.css` | Global theme, CSS variables, utility classes |
| `client/index.html` | Font imports, PWA meta tags, viewport |
| `client/src/components/AppLayout.tsx` | Bottom navigation |
| `client/src/components/CourseIcon.tsx` | Course doodle icons |
| `client/src/components/AchievementSticker.tsx` | Achievement sticker images |
| `client/src/components/DoodlePicker.tsx` | Course icon picker |
| `client/src/lib/i18n.ts` | All UI strings (3 languages) |
