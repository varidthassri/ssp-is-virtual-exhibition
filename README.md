# OpenVGAL Virtual Gallery

Your virtual 3D art gallery is ready to deploy!

## Quick Start

1. Extract this ZIP to your web server folder
2. Open viewer.html in a browser (or serve with any web server)

Your images are already included in the ZIP under these folders:
- SSP-IS-FAIR-2024-M2/
- SSP-IS-FAIR-2024-M4/
- SSP-IS-FAIR-2025-M2/
- SSP-IS-FAIR-2026-M2/
- SSP-IS-FAIR-2026-M5/
- SSP-IS-FAIR-2026-M5#1/

## Folder Structure

```
your-gallery/
├── viewer.html         # Main viewer
├── building_v2.json    # Gallery configuration
├── declarations.js     # Path configuration
├── templates/          # 3D room templates
├── materials/          # Textures and materials
├── SSP-IS-FAIR-2024-M2/               # Your images
├── SSP-IS-FAIR-2024-M4/               # Your images
├── SSP-IS-FAIR-2025-M2/               # Your images
├── SSP-IS-FAIR-2026-M2/               # Your images
├── SSP-IS-FAIR-2026-M5/               # Your images
├── SSP-IS-FAIR-2026-M5#1/               # Your images
├── overlay.js          # UI overlay
├── overlay.html        # UI overlay markup
├── overlay.css         # UI styles
└── babylon.js          # 3D engine
```

## Deploying to a Subfolder

This gallery works in any subfolder — just extract and serve. All paths are
relative to viewer.html, so no configuration needed. For example:
- https://example.com/ (root)
- https://example.com/gallery/ (subfolder)
- https://example.com/art/my-gallery/ (nested subfolder)

If you need to customize paths, edit `declarations.js`.

## Custom Logo

Replace `materials/logo.png` with your own image.
Use white artwork on a black background (the white areas will glow).
Recommended size: 1024x512 px, PNG format.

## Attribution

This pack resolves `overlay.html` locally, so removing the
`Made with OpenVGal` link from that file removes it from your gallery (MIT licence).

## Show it off
Once your gallery is online, add it to the showcase: https://openvgal.com/showcase

## Need Help?

Visit https://openvgal.com for documentation and support.

Generated with OpenVGAL Generator
