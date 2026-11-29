# Contribution Snake Workflow Configuration

This repository includes [`.github/workflows/snake.yml`](./snake.yml) using `Platane/snk/svg-only@v3` to generate animated contribution snake SVGs in dark violet/purple tones.

## How It Works

- **Triggers:** Runs on push to `main`, daily at `00:00 UTC`, or manually via **Actions -> Generate Contribution Snake -> Run workflow**.
- **Output Branch:** Generated files (`github-contribution-grid-snake.svg` and `github-contribution-grid-snake-dark.svg`) are pushed to the orphan `output` branch using `GITHUB_TOKEN` (no extra PAT secret required when `permissions: contents: write` is enabled).

## Activating the Animated Snake in `README.md`

After pushing `main` and confirming the **Generate Contribution Snake** action has created the `output` branch, you can replace the `ghchart.rshah.org` image in `README.md` with:

```html
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/ZidanArdi/ZidanArdi/output/github-contribution-grid-snake-dark.svg"
  />
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/ZidanArdi/ZidanArdi/output/github-contribution-grid-snake.svg"
  />
  <img
    alt="GitHub contribution snake animation"
    src="https://raw.githubusercontent.com/ZidanArdi/ZidanArdi/output/github-contribution-grid-snake-dark.svg"
    width="95%"
  />
</picture>
```
