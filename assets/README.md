# Assets Directory

This directory contains all images and resources for the Snoqualmie Figure Skating Club website.

## Directory Structure

```
assets/
├── images/          # All image files
├── css/            # Additional CSS files (if needed)
└── js/             # Additional JavaScript files (if needed)
```

## Downloaded Assets

### Images

1. **ice-skater.jpg** (90KB)
   - Source: Original Snoqualmie FSC website
   - Usage: U.S. Figure Skating section
   - Location: `assets/images/ice-skater.jpg`

2. **hero-background.jpg** (339KB)
   - Source: Unsplash (figure skating image)
   - Usage: Hero section background
   - Location: `assets/images/hero-background.jpg`

## Adding New Assets

To add new images or assets:

1. Place files in the appropriate subdirectory
2. Reference them in your HTML using relative paths:
   ```html
   <img src="assets/images/your-image.jpg" alt="Description" />
   ```
3. For CSS background images:
   ```css
   background-image: url("assets/images/your-image.jpg");
   ```

## Optimization Tips

- Compress images before adding them to reduce file size
- Use appropriate formats: JPEG for photos, PNG for logos/graphics
- Consider using WebP format for better compression
- Maintain aspect ratios when resizing

## Notes

All assets have been organized from the original Snoqualmie FSC website to maintain consistency with the club's existing branding and visual identity.
