# 🤖 Commit Robot

A little robot that drives under your GitHub contribution graph and places each green cube, one day of your **real** commits, into its square. It's an animated SVG for your profile README, rebuilt every day by a GitHub Action.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Supull/Supull/output/commit-robot-warehouse-dark.svg">
  <img alt="Warehouse robot placing commits into a contribution graph" src="https://raw.githubusercontent.com/Supull/Supull/output/commit-robot-warehouse.svg">
</picture>

**Two robots to choose from:**

| `warehouse` | `humanoid` |
|---|---|
| A forklift bot that raises its lift to slot each cube in | A humanoid that tosses each cube up into place |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Supull/Supull/output/commit-robot-humanoid-dark.svg">
  <img alt="Humanoid robot placing commits into a contribution graph" src="https://raw.githubusercontent.com/Supull/Supull/output/commit-robot-humanoid.svg">
</picture>

## Features

- Uses your actual contribution calendar from the GitHub GraphQL API
- Light and dark versions that follow the viewer's theme
- Pure SVG (SMIL) animation, so no JavaScript and it works inside GitHub READMEs
- One loop takes about a minute however busy your year was
- Hover a cube to see that day's count
- No dependencies, just Node 18+

## Setup (2 minutes)

**1.** In your profile repo (`YOUR_USERNAME/YOUR_USERNAME`), create `.github/workflows/commit-robot.yml`:

```yaml
name: Commit robot

on:
  schedule:
    - cron: "17 3 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Supull/commit-robot@main
        with:
          outputs_dir: dist

      - name: Publish to the "output" branch
        run: |
          cd dist
          git init -q -b output
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -q -m "Update commit robot"
          git push -f "https://x-access-token:${{ secrets.GITHUB_TOKEN }}@github.com/${{ github.repository }}.git" output
```

**2.** Go to **Actions → Commit robot → Run workflow**.

**3.** Add it to your `README.md` (replace `YOUR_USERNAME` in all four places):

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/commit-robot-warehouse-dark.svg">
  <img alt="Commit robot" src="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/commit-robot-warehouse.svg">
</picture>
```

For the other robot, change `warehouse` to `humanoid`.

## Action inputs

| Input | Default | Description |
|---|---|---|
| `github_user` | repo owner | Whose contributions to draw |
| `github_token` | `github.token` | Token used to read the calendar |
| `styles` | `warehouse,humanoid` | Which robots to build |
| `outputs_dir` | `dist` | Where the SVGs are written |

Files written: `commit-robot-<style>.svg` and `commit-robot-<style>-dark.svg`.

## Run it locally

```bash
node scripts/commit-robot.mjs --sample --out=preview                      # fake data, no token
GITHUB_TOKEN=<token> node scripts/commit-robot.mjs --user=octocat --out=preview
```

## Tips

- **Private contributions** show up if you turn on *Settings → Public profile → Include private contributions on my profile*.
- The bot's commits go to the `output` branch, so they don't add squares to your graph.
- If the workflow can't push, set *Settings → Actions → General → Workflow permissions* to **Read and write**.

## Contributing

New robot styles, themes and ideas are welcome. Open an issue or a PR.

## License

[MIT](LICENSE) © Supull
