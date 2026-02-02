# Image Generation Workflow

> High-level overview of the asset generation pipeline for Vibe Kitchen.
> For tool selection rationale, see [tool-selection-rationale.md](./tool-selection-rationale.md).

## Overview

All visual assets are generated using AI tools with APIs, enabling an agentic workflow where assets go from prompt to game-ready with no manual intervention.

```
Define Style → Generate Assets → Export → Game-Ready
     ↓              ↓              ↓
Style DNA     Tool APIs      PNG/SVG
Prompt Block  (Recraft,      with
              Leonardo)      transparency
```

## Tools

| Asset Type | Tool | Output Format |
|------------|------|---------------|
| Icons (upgrades, currency, achievements) | Recraft | SVG (scalable) |
| UI elements (buttons, frames, panels) | Recraft | SVG or PNG |
| Backgrounds (kitchen scenes) | Leonardo AI | PNG |
| Dish visuals (burger, pizza, etc.) | Leonardo AI | PNG with transparency |

## Workflow Steps

### 1. Define Style DNA

Before generating any assets, establish a reusable prompt block that defines the visual identity:

```
[VIBE KITCHEN STYLE DNA]
cozy hand-drawn illustration, warm cream and terracotta color palette,
soft ambient lighting, rounded friendly shapes, kitchen aesthetic,
watercolor-adjacent textures, idle game art style
```

This block is included in every prompt to maintain consistency.

### 2. Lock Color Palette

Define hex codes to enforce across all assets:

| Color | Hex | Usage |
|-------|-----|-------|
| Warm cream | #F5E6D3 | Backgrounds, UI base |
| Terracotta | #D4A574 | Accents, warm tones |
| Burnt orange | #CC7A4C | Highlights, food |
| Soft sage | #A8B89C | Secondary accents |
| Wood brown | #8B6914 | Furniture, frames |
| Accent gold | #E8B84A | Currency, achievements |

### 3. Generate Assets by Category

Generate assets in batches by type to maintain consistency within each category.

**Order of generation:**
1. Kitchen backgrounds (1-3 variations)
2. All upgrade icons (8 total, single batch)
3. Dish visuals (main click targets)
4. UI elements (buttons, frames, currency icon)
5. Decorative/particle elements

### 4. Export Settings

| Tool | Format | Settings |
|------|--------|----------|
| Recraft | SVG | Vector output for infinite scaling |
| Recraft | PNG | Transparent background enabled |
| Leonardo AI | PNG | Transparency mode ON, Alchemy ON |

### 5. Integration

Assets export directly to `assets/images/` folder, organized by type:

```
assets/images/
├── icons/          # Upgrade icons (SVG)
├── dishes/         # Click target visuals (PNG)
├── backgrounds/    # Kitchen scenes (PNG)
└── ui/             # Buttons, frames, panels (SVG/PNG)
```

## API Integration

Both tools support programmatic generation:

- **Recraft**: REST API + MCP integration (works with Claude Code)
- **Leonardo AI**: REST API with custom model training support

This enables an agentic workflow where asset requests can be fulfilled automatically.

## Style Consistency Fallback

If style drift occurs across batches:
1. Use Scenario.gg to train a custom model on initial hero assets
2. Generate all remaining assets through the trained model
3. Cost: ~$45/month but guarantees perfect consistency
