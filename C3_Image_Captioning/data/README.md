# C3 data: Flickr8k

- **Source:** Kaggle, "flickr8k" (adityajn105/flickr8k).
- **Contents:** 8,091 images in `Images/` and `captions.txt` (40,455 captions, about 5 per image).
- **Split (full run, `QUICK = False`):** by image, 6,000 train / 1,000 validation / remaining test. Seed 42.

## How to get it

The data is **not** stored in this repository. The notebook downloads it with the Kaggle CLI:

```
kaggle datasets download -d adityajn105/flickr8k --unzip -p data
```

This needs your own Kaggle API credentials, set outside the notebook (`~/.kaggle/kaggle.json` or the `KAGGLE_API_TOKEN` environment variable). Never commit a key. On Kaggle itself, attach the dataset with "Add Input" instead.

## Not committed

`data/`, `feats_*.pt` (cached CNN features) and `kaggle.json`.

## Files the notebook writes

`results.csv`, `figures/caption_lengths.png`, `figures/loss_curves.png`, `figures/examples.png`
