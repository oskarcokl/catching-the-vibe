# Vibe Kitchen - Master Plan

Building a complete idle/clicker game using only AI-generated assets and code, publishing to CrazyGames.com.

---

## 1. CrazyGames Technical Requirements

**File Size Limits:**
- Max total: 250MB
- Max file count: 1,500 files
- Initial download: ≤50MB (≤20MB for mobile homepage)

**Browser/Device Support:**
- Chrome, Edge, Safari
- Chromebook (4GB RAM minimum)
- Mouse, keyboard, and touch input
- Landscape mode required (portrait allowed with mobile optimization)

**SDK Integration:**
- Include CrazyGames SDK v2 in `index.html`
- Implement gameplay start/stop events
- Sitelock must whitelist `crazygames.com` domains

---

## 2. Technology Stack

- **Vanilla TypeScript + DOM** - No framework needed for idle games
- **Vite** - Fast bundler, excellent dev experience
- **CSS** - For all UI styling and animations

---

## 3. AI Tools

### Visual Assets
| Tool | Use For |
|------|---------|
| Recraft | Icons, sprites, UI elements |
| Leonardo AI | Background art, textures |

### Audio
| Tool | Use For |
|------|---------|
| Suno / AIVA | Background music |
| ElevenLabs | Sound effects |

### Code
- Claude - All game code

---

## 4. Game Design

### Theme: "Vibe Kitchen"
A cozy restaurant idle game where you cook dishes to earn money and upgrade your kitchen.

### Core Loop
```
Click to Cook → Earn $ → Buy Upgrades → Cook Faster → Repeat
```

### Currency
- **Coins ($)** - Primary currency from serving dishes

### Upgrades
| Tier | Upgrade | Effect | Flavor |
|------|---------|--------|--------|
| 1 | Better Knife | +1 click power | Chop faster |
| 2 | Sous Chef | +1 $/sec auto | Hired help |
| 3 | Bigger Pan | +5 click power | Cook more at once |
| 4 | Line Cook | +5 $/sec auto | Kitchen staff |
| 5 | Gas Stove | +25 click power | Professional heat |
| 6 | Head Chef | +25 $/sec auto | Manages kitchen |
| 7 | Industrial Kitchen | +100 click power | Scale up |
| 8 | Restaurant Chain | +100 $/sec auto | Passive income |

### Visual Elements
- **Main Click Target**: A dish being prepared (burger, pizza, etc.)
- **Background**: Kitchen scene
- **Upgrade Icons**: Kitchen tools and staff
- **Particle Effects**: Steam, sparkles on click

### Audio
- Click SFX: Sizzle, chop, ding sounds
- Background: Ambient kitchen/cafe music
- Purchase SFX: Cash register, upgrade whoosh

---

## 5. Project Structure

```
catching-the-vibe/
├── src/
│   ├── main.ts          # Entry point
│   ├── game.ts          # Game state & logic
│   ├── upgrades.ts      # Upgrade definitions
│   ├── ui.ts            # DOM manipulation
│   ├── save.ts          # Save/load system
│   └── utils.ts         # Number formatting, helpers
├── assets/
│   ├── images/          # AI-generated icons & art
│   └── audio/           # Music & SFX
├── public/
│   └── index.html       # Entry HTML with SDK
├── src/styles/
│   └── main.css         # All styling
├── package.json
├── vite.config.ts
└── tsconfig.json
```

---

## 6. Development Phases

### Phase 1: Project Setup
- [ ] Initialize Vite + TypeScript project
- [ ] Set up basic HTML/CSS structure
- [ ] Integrate CrazyGames SDK
- [ ] Create save/load system (localStorage)

### Phase 2: Core Loop
- [ ] Click mechanic → earn currency
- [ ] Upgrade system (click power, auto-generators)
- [ ] Number formatting (K, M, B, T notation)
- [ ] Offline progress calculation

### Phase 3: Content & Balance
- [ ] Implement 8 upgrades with progression curve
- [ ] Add achievements/milestones
- [ ] Balance testing

### Phase 4: Asset Generation
- [ ] Generate icons for upgrades (AI)
- [ ] Generate background/theme art (AI)
- [ ] Generate UI elements (AI)
- [ ] Generate ambient music loop (AI)
- [ ] Generate click/purchase sound effects (AI)

### Phase 5: Polish
- [ ] Add satisfying number animations
- [ ] Particle effects on clicks
- [ ] Save indicator, settings menu
- [ ] Mobile touch optimization

### Phase 6: Publish
- [ ] Bundle and optimize (target <20MB)
- [ ] Test CrazyGames SDK events
- [ ] Submit for review
- [ ] Basic Launch → Full Launch

---

## 7. Verification Checklist

### Pre-Submission
- [ ] Bundle size < 20MB
- [ ] Works on Chrome, Edge, Safari
- [ ] Touch controls work on mobile
- [ ] CrazyGames SDK events firing
- [ ] No console errors
- [ ] Save/load persists correctly

---

## 8. Resources

- [CrazyGames Developer Portal](https://developer.crazygames.com/)
- [CrazyGames Technical Requirements](https://docs.crazygames.com/requirements/technical/)
- [CrazyGames HTML5 SDK](https://docs.crazygames.com/sdk/html5-v2/intro/)
- [Recraft](https://www.recraft.ai/generate/game-assets)
- [Suno](https://suno.ai/)
