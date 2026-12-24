# 1.2.0 — 2026-12-24

- Share descriptive fields between index and detail responses. Listing rows can include title, channel, thumbnail, duration, publish date, likes and views before playback is loaded.
- Requires `eaf-base-api>=5.1.0`.

# 1.1.0

Release 1.1.0

Update pagination handling, validation, and documentation.

Changes since v1.0.1:

```text
README.md          | 14 +++++++++
 bellesa_api/api.py | 91 +++++++++++++++++++++---------------------------------
 pyproject.toml     |  4 +--
 3 files changed, 51 insertions(+), 58 deletions(-)
```

# Changelog

## 1.0.1 - 2026-11-14

- Preserve structured credits and roles for media library metadata export.
