<<<<<<< HEAD
# Highsecure.ledkeyboard.v1
=======
# LED Keyboard wallpapers

Phone wallpapers for the Wallpaper tab of the LED Keyboard app. The app reads
`wallpapers/manifest.json` through jsDelivr; image paths in the manifest are relative to the
manifest's folder.

- Manifest version: **8** (updated 2026-12-03)
- Wallpapers: **236**, all free. Image 1080×2400 WebP, thumbnail 360×800 WebP.

## Link for remote config

Firebase Remote Config key `wallpaper_config`:

```json
{"enabled": true, "manifest_url": "https://cdn.jsdelivr.net/gh/<owner>/<repo>@v8/wallpapers/manifest.json"}
```

Always point at a tag (`@v8`), not a branch: jsDelivr caches a tag for good, while a branch
link can serve a stale manifest for up to 12 hours and mix old and new images.

## Layout

```
wallpapers/
  manifest.json      list of categories and wallpapers
  images/<id>.webp   full wallpaper
  thumbs/<id>.webp   grid thumbnail
```

`manifest.json`:

| Field | Meaning |
|---|---|
| `version` | Raise it whenever any image changes. The app caches each image as `id@version`. |
| `updated_at` | Date of this build. |
| `categories[]` | `id`, `name` per language (`en`, `vi`; the app falls back to `en`), `order` of the chip. |
| `items[].id` | Unique wallpaper id, also the file name. |
| `items[].category_id` | One of the category ids. Categories without items are hidden. |
| `items[].image`, `items[].thumb` | Paths relative to `wallpapers/` (full `https://` URLs also work). |
| `items[].width`, `items[].height` | Size of the full image. |
| `items[].keyboard_name`, `items[].keyboard_id` | Keyboard theme the wallpaper was made from (`keyboard_id` is null for themes not on the server yet). |
| `items[].hot` | Shown first in the Trending chip. |

| Category | Tên | id | Wallpapers |
|---|---|---|---|
| Christmas | Giáng sinh | `christmas` | 6 |
| Mechanical | Cơ học | `mechanical` | 23 |
| Kawaii | Kawaii | `kawaii` | 17 |
| Cute | Dễ thương | `cute` | 10 |
| Minimal | Tối giản | `minimal` | 8 |
| Anime | Anime | `anime` | 20 |
| Neon | Neon | `neon` | 20 |
| Art | Nghệ thuật | `art` | 20 |
| Love | Tình yêu | `love` | 20 |
| Couple | Cặp đôi | `couple` | 14 |
| Girl | Cô gái | `girl` | 14 |
| Animal | Động vật | `animal` | 12 |
| Fantasy | Huyền ảo | `live` | 20 |
| Sport | Thể thao | `sport` | 12 |
| Color | Màu sắc | `color` | 20 |

## Updating

Do not edit this repo by hand. In the app project:

1. Build the images (`tools/build_wallpapers.py`, `tools/build_wallpapers_legacy.py`).
2. Raise `MANIFEST_VERSION` in `tools/assemble_wallpapers.py`, then run it. It checks every file
   and rewrites this folder (`data_test/wallpapers/github-repo`).
3. Copy the folder here, commit, and tag it `v<version>`; push the tag.
4. Change `manifest_url` in remote config to the new tag.
>>>>>>> origin/master
