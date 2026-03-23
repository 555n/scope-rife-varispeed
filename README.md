# Scope RIFE-Varispeed

Adaptive frame interpolation for [Daydream Scope](https://daydream.live) using RIFE's batched subdivision.

Variant of RIFE-Buffered optimised for variable-rate output. Caps at 8x on MPS (3 batched model calls) for consistent performance on Apple Silicon.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Target FPS | 0-240 | 24 | Target output frame rate |

## Install

In Scope **Settings > Nodes**, paste:
```
git+https://github.com/555n/scope-rife-varispeed.git
```

## Notes

- Shares RIFE HDv3 model with RIFE-Buffered
- Handles both list and tensor input formats from upstream pipelines
- Postprocessor — add after diffusion pipeline

MIT License
