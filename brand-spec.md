# 会员等级页视觉系统

## Color tokens

```css
:root {
  --bg: oklch(15% 0.018 90);
  --surface: oklch(98% 0.004 90);
  --fg: oklch(20% 0.012 80);
  --muted: oklch(56% 0.012 80);
  --border: oklch(90% 0.006 85);
  --accent: oklch(73% 0.105 72);
}
```

Additional action color used only for claim/renew buttons: `oklch(65% 0.22 25)`.

## Type

- Display: `-apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`
- Body: `-apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`
- Mono: `ui-monospace, "SF Mono", Menlo, Monaco, Consolas, monospace`

## Layout posture

- 390px mobile canvas with a long vertical scroll; bottom renewal CTA stays fixed.
- Top section uses dark radial gradients, soft spotlight, elliptical progress track, and the provided rotating video as the single motion flourish.
- Information card floats across the dark-to-light transition with high radius and soft black shadow.
- White content area uses compact two/three-column benefit cards, red action pills, and pale warm benefit backgrounds.
- Accent budget is split: gold for level identity, red only for claim/renew actions.
