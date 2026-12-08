# Image Performance Improvements

## Changes made

- Created optimized JPEG versions of the large travel, vehicle, service, and contact images. The 17 optimized files referenced by the site total about 1.9 MB, compared with about 23.6 MB for their original images.
- Updated the site to use the optimized files.
- Added native lazy loading and asynchronous decoding to images below the initial viewport, including the Fleet, Packages, Services, About, and Inquiry sections.
- Changed the About section's decorative background from a CSS background to a lazy-loaded image.
- Preloaded the hero background image with high priority.

The original image files remain in `public/`; the size comparison above describes the optimized files now used by the page, not the total size of all files copied into the production deployment. The transparent animated van remains a PNG to preserve its transparency.

## Validation

- `npm run build` passed, and the optimized images were present in the production output.
- Targeted ESLint checks passed for the updated components outside Fleet and Packages.
- `npm run lint` reports existing unused `idx` variables in `src/components/Fleet.jsx` and `src/components/Packages.jsx`.

Deploy the updated site to apply these changes to production.
