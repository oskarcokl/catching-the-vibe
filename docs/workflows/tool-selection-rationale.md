# Tool Selection Rationale

> Why we chose Recraft and Leonardo AI for Vibe Kitchen's asset generation pipeline.

## Requirements

The asset generation workflow needed to satisfy these constraints:

1. **Agentic/automated** - API access for programmatic generation
2. **Game-ready output** - No manual touch-ups or background removal
3. **Style consistency** - Cohesive visual identity across all assets
4. **Cost effective** - Reasonable pricing for indie game development

## Tools Evaluated

| Tool | API | Native Transparency | Style Consistency | Verdict |
|------|-----|---------------------|-------------------|---------|
| Recraft | Yes (+ MCP) | Yes | Good (presets, references) | **Selected for icons/UI** |
| Leonardo AI | Yes | Yes | Excellent (custom models) | **Selected for backgrounds/dishes** |
| Midjourney | No | No | Good (--sref) | Rejected |
| DALL-E 3 | Yes | No | Poor | Rejected |
| GPT-image-1 | Yes | Yes | Poor | Backup option |
| Stable Diffusion | Yes (self-host) | Via LayerDiffuse | Excellent (LoRA) | Complexity too high |
| Scenario.gg | Yes | Yes | Excellent (custom models) | Fallback for consistency |

## Why Recraft for Icons & UI

### Strengths

1. **Native SVG output** - First AI tool with true text-to-vector generation. Icons scale perfectly to any resolution (mobile to desktop).

2. **MCP integration** - Works directly with Claude Code, enabling prompts like "generate an upgrade icon for a chef's knife" without leaving the development environment.

3. **Transparent PNG** - When raster output is needed, transparency is native.

4. **Style presets** - Built-in styles (outline, flat, gradient, 3D) provide consistency without custom training.

5. **Cost** - $0.04/raster, $0.08/vector. Generating all icons and UI for the game costs under $5.

### Why Not Alternatives

- **Midjourney**: No API, TOS prohibits automation, no transparency
- **DALL-E 3**: No transparency support (deprecated in favor of GPT-image-1)
- **GPT-image-1**: Works, but no vector output and less suited for clean icon aesthetics

## Why Leonardo AI for Backgrounds & Dishes

### Strengths

1. **Alchemy rendering** - Premium feature that produces significantly higher quality backgrounds with better lighting and detail.

2. **Native transparency mode** - True alpha channel generation, not post-processing. Critical for dish visuals that need to float on backgrounds.

3. **Custom model training** - Can train on reference images to lock in the cozy restaurant aesthetic. 30-200 images creates a reusable style model.

4. **Phoenix model** - Latest model with superior prompt adherence and an illustrative quality that matches the cozy game aesthetic.

5. **API access** - Starts at $9/month for 3,500 credits, sufficient for all game assets.

### Why Not Alternatives

- **Midjourney**: Best visual quality but no API and no transparency
- **Stable Diffusion**: Requires self-hosting, complex setup (ComfyUI, LayerDiffuse, LoRA training)
- **GPT-image-1**: Good but less control over artistic style, no custom model training

## Why NOT Midjourney

Midjourney produces excellent art but is fundamentally unsuitable for an agentic workflow:

1. **No official API** - Only accessible via Discord bot
2. **TOS violation** - Terms explicitly prohibit automated/bot access
3. **No transparency** - All outputs are JPG, requiring post-processing
4. **Account ban risk** - Third-party APIs risk account termination

Midjourney is useful only for initial concept exploration, not production.

## Why NOT Stable Diffusion (Self-Hosted)

Stable Diffusion offers maximum control but at high complexity cost:

1. **Setup overhead** - ComfyUI, model selection, LayerDiffuse for transparency, LoRA training
2. **Infrastructure** - Requires GPU hosting (RunPod, etc.) or local hardware
3. **Maintenance** - Models, workflows, and dependencies need ongoing attention

For a small idle game, this complexity isn't justified when Recraft and Leonardo AI provide simpler paths.

## Fallback: Scenario.gg

If style drift becomes problematic across Recraft/Leonardo generations:

- **Custom model training** on 15-25 reference images
- **Guaranteed consistency** across all assets
- **Cost**: $45/month (Pro plan)
- **Trade-off**: Single tool for everything vs. specialized tools

## Cost Summary

| Tool | Plan | Monthly Cost | Assets Covered |
|------|------|--------------|----------------|
| Recraft | Pay-per-use | ~$3-5 | All icons, UI elements |
| Leonardo AI | API Basic | $9 | All backgrounds, dishes |
| **Total** | | **~$12-15** | Complete game assets |

This is significantly cheaper than alternatives while meeting all requirements.
