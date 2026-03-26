# OpenHeart UI/UX Design Specification

## Design Philosophy

### Concept: "Medical Precision meets Modern Clarity"

OpenHeart serves researchers, medical professionals, and fitness enthusiasts who need to monitor multiple heartrate bands in real-time. The interface must convey:

- **Precision**: Medical-grade accuracy and data clarity
- **Clarity**: Instantly readable metrics under stress
- **Depth**: Advanced HRV analytics available on demand

### Aesthetic Direction: Clinical Minimalist

A refined, clinical aesthetic inspired by medical instrumentation and diagnostic equipment. Not cold or sterile—warm, trustworthy, and clear.

- **Primary mood**: Focused, professional, calm
- **Differentiation**: Most heartrate apps use generic "health" aesthetics (greens, gradients, rounded everything). We use a distinctive dark-on-light high-contrast approach with precise data visualization.

---

## Color System

### Palette

```css
--color-bg-primary: #FAFAFA;        /* Warm off-white, never pure white */
--color-bg-secondary: #F0F0F0;     /* Subtle separation */
--color-bg-card: #FFFFFF;           /* Clean card surfaces */

--color-text-primary: #1A1A1A;     /* High contrast, never pure black */
--color-text-secondary: #5C5C5C;    /* Supporting text */
--color-text-muted: #8C8C8C;       /* Labels, hints */

--color-accent-primary: #E63946;   /* Heart/pulse - warm red */
--color-accent-secondary: #457B9D; /* Data/charts - muted blue */
--color-accent-success: #2A9D8F;   /* Healthy range - teal */
--color-accent-warning: #F4A261;   /* Caution - amber */
--color-accent-danger: #E76F51;    /* Alert - warm coral */

--color-chart-line: #E63946;       /* Primary chart line */
--color-chart-grid: #E5E5E5;       /* Chart grid lines */
--color-chart-fill: rgba(230, 57, 70, 0.1); /* Area fill under chart */
```

### Dark Mode (Optional)

```css
--color-bg-primary: #0D0D0D;
--color-bg-secondary: #1A1A1A;
--color-bg-card: #242424;

--color-text-primary: #F5F5F5;
--color-text-secondary: #A0A0A0;
--color-text-muted: #6C6C6C;

--color-chart-grid: #2A2A2A;
--color-chart-fill: rgba(230, 57, 70, 0.15);
```

---

## Typography

### Font Stack

**Display (Headings, Metrics):**
- Primary: `"DM Sans"` - Geometric, readable, modern
- Fallback: `system-ui, sans-serif`

**Body (Descriptions, Labels):**
- Primary: `"IBM Plex Sans"` - Technical, precise, medical feel
- Fallback: `system-ui, sans-serif`

**Monospace (Timestamps, Data):**
- Primary: `"JetBrains Mono"` - For timestamps, raw values
- Fallback: `ui-monospace, monospace`

### Type Scale

```css
/* Fluid typography with clamp */
--text-xs: 0.75rem;    /* 12px - labels, hints */
--text-sm: 0.875rem;    /* 14px - secondary text */
--text-base: 1rem;     /* 16px - body */
--text-lg: 1.125rem;   /* 18px - emphasized */
--text-xl: 1.25rem;    /* 20px - section headers */
--text-2xl: 1.5rem;    /* 24px - card titles */
--text-3xl: 2rem;      /* 32px - page titles */
--text-4xl: 2.5rem;    /* 40px - hero metrics */
--text-5xl: 3.5rem;    /* 56px - BPM display */

/* Line heights */
--leading-tight: 1.2;
--leading-normal: 1.5;
--leading-relaxed: 1.7;

/* Font weights */
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

---

## Spacing System

### Base Unit: 4px

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */

/* Component-specific */
--card-padding: var(--space-5);
--card-radius: 8px;
--button-radius: 6px;
--input-radius: 4px;
```

---

## Layout Structure

### Main Layout

```
┌──────────────────────────────────────────────────────────────┐
│ HEADER (64px)                                                │
│ [Logo] [Title]              [Connection Status] [Settings]  │
├──────────────────────────────────────────────────────────────┤
│  STATS BAR                                                   │
│  [Total Bands: 30] [Connected: 6] [Avg BPM: 72]             │
├──────────────────────────────────────────────────────────────┤
│  DASHBOARD GRID (6×5 for ESP32s × Bands)                    │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐      │
│  │ ESP1 │ │ ESP2 │ │ ESP3 │ │ ESP4 │ │ ESP5 │ │ ESP6 │      │
│  │Band1 │ │Band1 │ │Band1 │ │Band1 │ │Band1 │ │Band1 │      │
│  │Band2 │ │Band2 │ │Band2 │ │Band2 │ │Band2 │ │Band2 │      │
│  │Band3 │ │Band3 │ │Band3 │ │Band3 │ │Band3 │ │Band3 │      │
│  │Band4 │ │Band4 │ │Band4 │ │Band4 │ │Band4 │ │Band4 │      │
│  │Band5 │ │Band5 │ │Band5 │ │Band5 │ │Band5 │ │Band5 │      │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘      │
└──────────────────────────────────────────────────────────────┘
```

### Responsive Breakpoints

- **Mobile** (< 640px): Single column, vertical scroll
- **Tablet** (640px - 1024px): 2-column grid
- **Desktop** (1024px - 1440px): 3-column grid
- **Large** (> 1440px): Full 6-column with expanded side panel

---

## Components

### 1. Band Card

```css
.band-card {
  background: var(--color-bg-card);
  border: 1px solid var(--color-bg-secondary);
  border-radius: var(--card-radius);
  padding: var(--card-padding);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.band-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transform: translateY(-2px);
}

/* States */
.band-card--connected { border-left: 3px solid var(--color-accent-success); }
.band-card--warning { border-left: 3px solid var(--color-accent-warning); }
.band-card--error { border-left: 3px solid var(--color-accent-danger); }
.band-card--offline { opacity: 0.5; }
```

**Content**:
- Device label (e.g., "ESP32-1")
- Band number (e.g., "Band 1")
- Large BPM display (e.g., "72")
- Mini sparkline (last 30 seconds)
- Status indicator dot

### 2. Expanded Band Modal

**Trigger**: Click on band card

**Content**:
- Large BPM with pulse animation
- Real-time uPlot line chart (5-minute window)
- HRV Metrics panel: SDNN, RMSSD, pNN50
- R-R interval display
- Session duration
- Export button

**Settings**
- Set age, weight, height and sex
- Calculate zones based on that
- Change name to display (Ex. BAND 1 --> Peter T.)
- Create database based on names, so on different sessions students can have diferent bands but still maintain the same data/stats.

### 3. Header Bar

```css
.header {
  height: 64px;
  background: var(--color-bg-primary);
  border-bottom: 1px solid var(--color-bg-secondary);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--space-6);
}
```

**Elements**:
- Logo + "OpenHeart" title (left)
- Connection indicator: Green dot + "6 devices connected" (center-right)
- Settings gear icon (right)

### 4. Stats Summary Bar

```css
.stats-bar {
  background: var(--color-bg-secondary);
  border-radius: var(--card-radius);
  padding: var(--space-4) var(--space-6);
  display: flex;
  gap: var(--space-8);
}
```

**Metrics**:
- Total Bands: 30
- Connected: 6 ESP32s
- Average BPM: 72
- Data Rate: 10 msgs/sec

### 5. Settings Panel

**Sections**:
- Serial Port Selection (dropdown)
- MQTT Topic Configuration
- Data Retention (slider: 7-90 days)
- Refresh Rate (slider: 50-500ms)
- Theme Toggle (Light/Dark)
- Export Options

---

## Chart Specifications

### uPlot Configuration

```javascript
const chartOptions = {
  width: 400,
  height: 150,
  title: "",
  class: "heartrate-chart",
  style: {
    background: "transparent",
    fontSize: "11px",
    fontFamily: "JetBrains Mono, monospace",
  },
  scales: {
    x: { time: true },
    y: { auto: true, range: [40, 200] },
  },
  series: [
    {},
    {
      stroke: "#E63946",
      width: 2,
      fill: "rgba(230, 57, 70, 0.1)",
      points: { show: false },
    },
  ],
  axes: [
    { stroke: "#E5E5E5", grid: { show: true } },
    { stroke: "#E5E5E5", grid: { show: true }, values: (u, v) => v + " BPM" },
  ],
};
```

### Chart Behavior
- 5-minute rolling window
- Smooth append (no full redraw)
- 60fps target rendering
- Auto-scale Y-axis (min 40, max 200 BPM)

---

## Animations

### Page Load Sequence

1. **Header** fades in (0ms, 200ms)
2. **Stats bar** slides down (100ms delay, 300ms)
3. **Band cards** stagger in (200ms delay each, 150ms each)
4. **Charts** draw in (400ms delay)

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes cardIn {
  from { transform: translateY(20px) scale(0.95); opacity: 0; }
  to { transform: translateY(0) scale(1); opacity: 1; }
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.bpm-display--live {
  animation: pulse 1s ease-in-out infinite;
}
```

---

## Empty States

### No Devices Connected
```
┌────────────────────────────────────┐
│         No Devices Found           │
│                                    │
│  Connect an ESP32 via USB to       │
│  start monitoring heartbeat bands. │
│                                    │
│  [Refresh Ports]                   │
└────────────────────────────────────┘
```

### No Data Yet
```
┌────────────────────────────────────┐
│       Waiting for Data...          │
│                                    │
│  Listening for heartrate signals.  │
│  Data will appear when bands       │
│  send readings.                    │
└────────────────────────────────────┘
```

---

## Accessibility

- WCAG 2.1 AA compliance
- Keyboard navigation (Tab, Enter, Escape)
- Focus visible indicators
- Screen reader labels
- Color contrast minimum 4.5:1

```css
*:focus-visible {
  outline: 2px solid var(--color-accent-primary);
  outline-offset: 2px;
}
```

---

## File Structure

```
src/
├── routes/
│   ├── +page.svelte          # Dashboard
│   └── settings/
│       └── +page.svelte      # Settings
├── lib/
│   ├── components/
│   │   ├── BandCard.svelte
│   │   ├── BandModal.svelte
│   │   ├── Header.svelte
│   │   ├── StatsBar.svelte
│   │   ├── HeartrateChart.svelte
│   │   └── SettingsPanel.svelte
│   ├── stores/
│   │   └── bands.ts          # Band state
│   └── styles/
│       └── design-tokens.css # CSS variables
└── app.css                   # Global styles
```
