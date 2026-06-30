# svach-assets

Static 3D assets (models, HDRIs, floor textures) for [svach.nalabs.dev](https://svach.nalabs.dev),
served over jsDelivr's global edge CDN so the heavy forest loads fast everywhere. These files are the
same ones the live site serves publicly; no application source lives here.

Versioned by tag (`s13`, `s14`, ...) matching the site's `ASSET_VERSION`. jsDelivr caches each tag
immutably, so a tag is never moved - new assets get a new tag.

Assets: Meshy-generated GLBs (geometry-only Draco, lossless), Poly Haven CC0 HDRIs, CC0 floor textures.
