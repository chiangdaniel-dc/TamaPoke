# Custom pets

Art for creatures that only exist in this version. `tools/pack_pmd.py <dex>` uses a
folder here instead of downloading SpriteCollab's: `NNNN` is the normal colouring and
`NNNNs` the shiny one.

| Folder | Pet |
|---|---|
| `0083`, `0083s` | **Kurasi**, a black Hokkaido Ken (the shiny is red). Edited from SpriteCollab's Poochyena, CC BY-NC 4.0; see `CREDITS.md`. |

Each action is one PNG sheet with a transparent background, frames left to right, and
`AnimData.xml` holds the frame sizes and timings. Every sheet has a single row except
Walk, where only row 3 (right) and row 7 (left) are filled in, because those are the
only rows the packer reads.

After changing a sheet:

```bash
python3 tools/pack_pmd.py 83       # writes tools/sdcard/mons/p083.bin and ps083.bin
python3 tools/make_thumbs.py       # needs EVERY region's sprites in tools/sdcard/mons
python3 tools/send_sd.py           # copies them to the board's card
```

`python3 tools/pack_bundle.py` rebuilds the installer's `web/sprites-*.pak` files.
