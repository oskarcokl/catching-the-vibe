# AI Asset Generation Research for Vibe Kitchen

> Research compiled: February 2026
> Purpose: Evaluate AI tools for automated, game-ready asset generation

## Executive Summary

This research evaluates AI image generation tools for creating game-ready assets for Vibe Kitchen, a cozy restaurant idle game. The key requirements are:

1. **Agentic workflow** - API access for automation
2. **Game-ready output** - No manual touch-ups or background removal
3. **Style consistency** - Cohesive visual identity across all assets
4. **Asset types needed**: Upgrade icons (8+), dish visuals, kitchen backgrounds, UI elements

### Top Recommendations

| Use Case | Primary Tool | Why |
|----------|-------------|-----|
| **Icons & UI** | Recraft | Native SVG vectors, MCP integration, $0.04-0.08/image |
| **Backgrounds** | Leonardo AI | Alchemy rendering, custom model training, native transparency |
| **Sprites (if pixel art)** | PixelLab | Best agentic integration (MCP, Python SDK), sprite sheets |
| **Style consistency** | Scenario.gg | Custom model training on 15-25 reference images |
| **Budget option** | ComfyUI + RunPod | Full control, ~$0.01-0.02/image at scale |

### Tools NOT Recommended for Agentic Workflows

| Tool | Why Not |
|------|---------|
| **Midjourney** | No official API, TOS prohibits automation, no native transparency |
| **DALL-E 3** | No transparency support (use GPT-image-1 instead) |

---

## Detailed Tool Analysis

### 1. Recraft AI

**Best for: Icons, UI elements, vector graphics**

#### Strengths
- **Native SVG output** - First AI platform with true text-to-vector generation
- **MCP integration** - Direct integration with Claude Code for agentic workflows
- **Transparent PNG support** - Alpha channel included
- **Style presets** - Outline, flat, duotone, gradient, 3D
- **Brand consistency** - Upload reference images, lock color palettes

#### Pricing
| Output Type | Price |
|-------------|-------|
| Raster (PNG) | $0.04/image |
| Vector (SVG) | $0.08/image |

#### Best For Vibe Kitchen
- All 8 upgrade icons (knife, sous chef, pan, stove, etc.)
- Currency icons (coins)
- UI buttons, frames, panels
- Achievement badges

#### Limitations
- Less suited for complex scenes/backgrounds
- Upscaling doesn't support transparency yet

---

### 2. Leonardo AI

**Best for: Backgrounds, detailed visuals, textures**

#### Strengths
- **Alchemy feature** - Premium rendering with enhanced lighting/detail
- **Native transparency mode** - True alpha channel, not post-processing
- **Custom model training** - Train on 30-200 images for style lock
- **Elements feature** - Lock character/object consistency across generations
- **Phoenix model** - Superior prompt adherence, illustrative aesthetic

#### Pricing
- API starts at $9/month for 3,500 credits
- ~10-25 credits per image depending on settings

#### Best For Vibe Kitchen
- Kitchen background scenes
- Dish visuals (burger, pizza, etc.)
- Complex scenes with lighting
- Character art (if needed)

#### Recommended Settings
- Model: Phoenix 1.0 or Leonardo Kino XL
- Alchemy: ON for final assets
- Transparency: Enabled for sprites/dishes

---

### 3. OpenAI GPT-image-1

**Best for: Quick generation with native transparency**

#### Critical Note
**Use GPT-image-1, NOT DALL-E 3** - Only GPT-image-1 supports transparent backgrounds.

#### Strengths
- **Native transparency** - `background: "transparent"` parameter
- **Simple API** - Straightforward OpenAI integration
- **Good prompt adherence** - Understands complex descriptions

#### Pricing
| Quality | Price |
|---------|-------|
| Low | $0.011/image |
| Medium | $0.042/image |
| High | $0.167/image |

#### API Example
```python
from openai import OpenAI
client = OpenAI()

result = client.images.generate(
    model="gpt-image-1",
    prompt="cozy restaurant kitchen upgrade icon, chef's knife, warm colors, game asset style",
    size="1024x1024",
    background="transparent",
    quality="medium"
)
```

#### Limitations
- No style reference feature (unlike Midjourney --sref)
- Less consistent across sessions than trained models

---

### 4. Stable Diffusion (via ComfyUI + RunPod)

**Best for: Full control, custom pipelines, budget optimization**

#### Strengths
- **LayerDiffuse** - Native transparency generation (not post-processing)
- **LoRA training** - Custom style models in ~8 minutes, ~5MB files
- **Full automation** - ComfyUI workflows as JSON, API endpoints
- **Cost effective** - ~$0.01-0.02/image at scale

#### Recommended Setup
1. **Provider**: RunPod serverless ($0.22-0.50/hr for consumer GPUs)
2. **Model**: SDXL base + custom LoRA
3. **Workflow**: ComfyUI with LayerDiffuse for transparency

#### LoRA Training for Style Consistency
- Curate 30-50 reference images in target style
- Train using Kohya GUI or FluxGym
- Use trigger word in all prompts (e.g., "cozy_kitchen_style")

#### Best Models for Game Assets
| Asset Type | Model |
|------------|-------|
| Icons | Game Icon Institute_mode (Civitai) |
| Backgrounds | SD3.5 + Depth ControlNet |
| Sprites | SDXL + custom LoRA |

#### Estimated Costs
- LoRA training: $5-20 one-time
- Generation: ~$1-2 per 100 assets on RunPod

---

### 5. PixelLab

**Best for: Pixel art style, sprite sheets, animations**

#### Strengths
- **Best agentic integration** - MCP server, Python SDK, JavaScript SDK
- **Sprite sheet export** - 8-directional animations
- **Game engine docs** - Godot, Unity integration guides
- **Transparent PNG** - Native support

#### Pricing
- $12-50/month depending on tier

#### Best For Vibe Kitchen
- If choosing pixel art style
- Character sprites with animations
- Tileset generation
- Food item sprites

#### MCP Integration
PixelLab has an MCP server that works directly with Claude Code, enabling prompts like:
> "Generate an 8-frame cooking animation for a chef character"

---

### 6. Scenario.gg

**Best for: Maximum style consistency via custom models**

#### Strengths
- **Custom model training** - Train on 15-25 reference images
- **Production API** - Full REST API with comprehensive docs
- **Style lock** - Consistent output across thousands of assets
- **Used by major studios** - Ubisoft, InnoGames, Mighty Bear Games

#### Pricing
- Pro plan required for API: $45-75/month

#### Best For Vibe Kitchen
- If style consistency is paramount
- Training a "cozy restaurant" model once, using forever
- Batch generation of consistent asset sets

#### Workflow
1. Create 15-25 reference images defining your style
2. Train custom Scenario model
3. Generate all assets using trained model
4. Consistent style guaranteed across all outputs

---

## Background Removal & Transparency

### Recommended Approaches (Best to Worst)

| Approach | Cost | Quality | Effort |
|----------|------|---------|--------|
| GPT-image-1 native | $0.04/image | High | None |
| Leonardo AI transparency mode | ~$0.02/image | Very High | None |
| LayerDiffuse (SD) | ~$0.01/image | High | Setup required |
| Photoroom API post-process | +$0.02/image | Very High | Pipeline step |
| rembg (open source) | Free | Good | Local processing |
| remove.bg | $0.23/image | Excellent | Expensive |

### Prompt Techniques to Avoid Background Removal
Include in prompts:
- "isolated on white background"
- "pure white background"
- "game asset, centered composition"
- "clean edges, no shadows on background"

---

## Style Consistency Techniques

### 1. Style DNA Prompt Block

Create a reusable prompt block for ALL generations:

```
[VIBE KITCHEN STYLE DNA]
cozy hand-drawn illustration, warm cream and terracotta color palette,
soft ambient lighting, rounded friendly shapes, kitchen aesthetic,
watercolor-adjacent textures, comfort food vibes, idle game art style
```

### 2. Color Palette Lock

Define and enforce hex codes:
- Warm cream: #F5E6D3
- Terracotta: #D4A574
- Burnt orange: #CC7A4C
- Soft sage: #A8B89C
- Wood brown: #8B6914
- Accent gold: #E8B84A

Include in prompts: `"color palette: #F5E6D3, #D4A574, #CC7A4C..."`

### 3. Reference Image Approaches

| Tool | Method |
|------|--------|
| Midjourney | `--sref [code] --sw 150` (concept only, not production) |
| Scenario.gg | Train custom model |
| Leonardo AI | Train Element, use style lock |
| ComfyUI | IP-Adapter with reference image |

### 4. LoRA Training (Stable Diffusion)

Most reliable for production consistency:
1. Curate 30-50 images in target style
2. Train LoRA (8 min, ~5MB file)
3. Apply to all generations with trigger word

---

## Recommended Workflow for Vibe Kitchen

### Phase 1: Define Visual Style
1. Generate 5-10 "hero" assets manually with careful prompting
2. Create reference sheets for icons, backgrounds, UI
3. Document your Style DNA prompt block
4. Extract and lock color palette

### Phase 2: Configure Tools

**Option A: Maximum Automation (Recommended)**
- Recraft (API) for icons/UI → SVG export
- Leonardo AI (API) for backgrounds/dishes → PNG with transparency
- MCP integration for both tools

**Option B: Maximum Consistency**
- Scenario.gg for everything
- Train one custom model
- All assets share identical style

**Option C: Budget Pipeline**
- ComfyUI + RunPod
- Train LoRA on reference images
- LayerDiffuse for transparency
- ~$20 for 1,000 assets

### Phase 3: Batch Generation

```
ASSET GENERATION ORDER:
1. Kitchen backgrounds (1-3 variations)
2. All 8 upgrade icons in single batch
3. Dish visuals (burger, pizza, etc.)
4. UI elements (buttons, frames, currency)
5. Particle effects / decorative elements
```

### Phase 4: Quality Control
1. Side-by-side review of all assets
2. Regenerate outliers with tighter constraints
3. Minimal human touch-up for logical errors only

---

## Cost Estimates

### Per-Asset Costs

| Tool | Icons | Backgrounds | Total (50 assets) |
|------|-------|-------------|-------------------|
| Recraft | $0.08 (SVG) | - | $4 |
| Leonardo AI | - | $0.10 | $5 |
| GPT-image-1 | $0.04 | $0.04 | $2 |
| ComfyUI/RunPod | $0.02 | $0.02 | $1 |

### Monthly Subscriptions

| Tool | Plan | Price |
|------|------|-------|
| Recraft | API (pay-per-use) | ~$5-10/month |
| Leonardo AI | API Basic | $9/month |
| Scenario.gg | Pro (for API) | $45/month |
| PixelLab | Standard | $12/month |

### Estimated Total for Vibe Kitchen Assets

**Minimal approach (Recraft + Leonardo API):**
- ~50 icons/UI: $4-5
- ~10 backgrounds/dishes: $1-2
- **Total: ~$10-15 one-time**

**With custom model training (Scenario.gg):**
- Subscription: $45/month
- Generation: included
- **Total: $45-90 for project duration**

---

## API Integration Summary

### Tools with Production APIs

| Tool | API Type | Docs |
|------|----------|------|
| Recraft | REST + MCP | recraft.ai/api |
| Leonardo AI | REST | docs.leonardo.ai |
| OpenAI (GPT-image-1) | REST | platform.openai.com |
| Scenario.gg | REST | scenario.com/docs |
| PixelLab | REST + MCP + SDKs | pixellab.ai/docs |
| Stability AI | REST | platform.stability.ai |

### Tools WITHOUT Suitable APIs

| Tool | Status |
|------|--------|
| Midjourney | No official API, TOS prohibits automation |
| DALL-E 3 | Deprecated, use GPT-image-1 |

---

## Final Recommendation

For Vibe Kitchen's agentic asset generation workflow:

### Primary Stack
1. **Recraft** for all icons and UI (SVG vectors, MCP integration)
2. **Leonardo AI** for backgrounds and dish visuals (Alchemy + transparency)

### Style Consistency
- Create Style DNA prompt block
- Lock color palette with hex codes
- Generate asset categories in single batches

### Fallback/Enhancement
- **Scenario.gg** if style drift becomes an issue (custom model training)
- **ComfyUI + LoRA** for maximum control and lowest cost

### Avoid
- Midjourney (no API, TOS issues)
- DALL-E 3 (no transparency, use GPT-image-1)
- Manual background removal (use native transparency)

---

## Sources

### Primary Research
- OpenAI Platform Documentation (platform.openai.com)
- Stability AI API (platform.stability.ai)
- Recraft AI (recraft.ai)
- Leonardo AI (leonardo.ai, docs.leonardo.ai)
- Scenario.gg (scenario.com)
- PixelLab (pixellab.ai)
- Civitai (civitai.com) - Game Icon models
- RunPod (runpod.io) - ComfyUI hosting

### Technical Guides
- LayerDiffuse: arxiv.org/html/2402.17113v1
- LoRA Training: stable-diffusion-art.com/train-lora/
- ComfyUI IP-Adapter: github.com/cubiq/ComfyUI_IPAdapter_plus

### Industry Examples
- Ubisoft + Scenario: scenario.com/case-studies
- InnoGames: scenario.com/customers
- Gamepack + Leonardo: leonardo.ai/news
