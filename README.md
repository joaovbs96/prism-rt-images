# PrismRT images

The full-size images and animations of the [PrismRT](https://github.com/joaovbs96/prism-rt) website: the gallery, the guides, the Python examples and their animations. They live here so that the renderer's repository stays small.

| Folder | Contents |
|---|---|
| `gallery/`, top level | The gallery and the home page |
| `guides/` | The figures of the guides and the reference |
| `examples/python/` | The full-size renders of the Python examples, as the examples write them |
| `animations/` | MP4 animations of three examples, with a poster frame each |

The PrismRT repository pins one commit of this repository in `docs/images.lock`; its `tools/docs/fetch_images.py` checks that commit out into `docs/images/` before the site is built. To change an image, commit it here, then update the pin there.

## Licence

PrismRT's renders of the project's own scenes are licensed under [CC BY 4.0](LICENSE), copyright 2025-2026 João Vítor Silva. Renders of third-party scenes, models and materials also follow the licence of what they show: see [ATTRIBUTION.md](ATTRIBUTION.md).
