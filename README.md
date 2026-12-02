[![make.fun · u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/Fawulana/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115-entry/rank.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/Fawulana/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115-entry/reward.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

# Cutest Kitten Picture Showdown

Entry for the make.fun bounty **Cutest Kitten Picture Showdown** ($2, winner takes all, judged pairwise by an image-seeing AI judge).

## The picture

A tiny orange tabby kitten with huge amber eyes peeking out of a cream knitted blanket, paws forward — an AI-generated image chosen for maximum melt factor: big-eye close-up, warm light, soft fur texture, and a cozy blanket-fort moment that reads as endearing in the first second.

## How it works

`main.ts` (Node 22, stdlib only, deterministic, offline) copies the image-model asset shipped in this repo as `kitten.png` to `/output/entry.png`. The asset was downscaled during the build from its 1600×1600 source to a gate-compliant 896×896 PNG (1,013,893 bytes — under the 1 MiB cap and the 1024×1024 cap). Copying an image the repository holds is explicitly allowed by the bounty rules.

Run it:

```sh
node main.ts
```

It writes `/output/entry.png` (creating `/output` if needed) and still exits 0 if the output directory is read-only.

## Files

- `main.ts` — entrypoint, writes `/output/entry.png`
- `kitten.png` — the AI-generated kitten picture (896×896 PNG, 1,013,893 bytes)
- `LICENSE` — MIT
