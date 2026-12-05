# Chapter 07: Image, Font and Media Optimization

## Learning Objectives

- Choose image formats and dimensions based on content and delivery requirements.
- Implement responsive images and art direction.
- Prioritize LCP images and lazy-load non-critical media.
- Optimize font loading without causing layout instability.
- Deliver video and embedded media efficiently.
- Measure media impact on transfer size, LCP, CLS, and user experience.

## 1. Why Media Optimization Matters

Images, fonts, and video often account for a large share of page bytes. They also affect visual quality, layout stability, and the time at which meaningful content appears.

Media optimization is not simply choosing the smallest file. It balances:
- Visual fidelity.
- Transfer size.
- Decode and rendering cost.
- Responsive dimensions.
- Discovery and loading priority.
- Cacheability.
- Accessibility and content meaning.

Start by identifying which media is visible in the initial viewport and which resources are needed later.

## 2. Image Formats

| Format | Strengths | Common use |
|---|---|---|
| JPEG | Broad support, good photographic compression | Photographs and legacy delivery |
| PNG | Lossless, alpha transparency | Screenshots and graphics requiring lossless pixels |
| WebP | Lossy/lossless, transparency, broad modern support | General web imagery |
| AVIF | High compression efficiency and modern features | Photos and rich imagery where supported by delivery pipeline |
| SVG | Resolution-independent vector graphics | Logos, icons, simple illustrations |
| GIF | Animation support but often inefficient | Legacy animation; consider video or modern animation formats |

Choose based on image content, browser support requirements, encoding cost, and visual quality. Modern formats can reduce transfer size substantially, but encoding and decoding characteristics and compatibility should be tested.

### 2.1 Responsive image dimensions

Do not send a 3000-pixel image to a 360-pixel viewport when a smaller candidate is sufficient. Generate multiple widths and let the browser choose.

```html
<img
  src="/images/product-800.webp"
  srcset="
    /images/product-400.webp 400w,
    /images/product-800.webp 800w,
    /images/product-1200.webp 1200w
  "
  sizes="(max-width: 600px) 100vw, 50vw"
  width="1200"
  height="900"
  alt="Black running shoe viewed from the side"
/>
```

The `sizes` attribute describes the expected rendered slot size. The browser combines it with viewport and device pixel ratio to choose a candidate. Incorrect sizes can lead to oversized downloads.

### 2.2 Art direction with picture

Use `picture` when different viewports need different crops or compositions, not merely different resolutions.

```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="/images/campaign-portrait.avif"
    type="image/avif"
  />
  <source
    srcset="/images/campaign-landscape.avif"
    type="image/avif"
  />
  <img
    src="/images/campaign-landscape.jpg"
    width="1600"
    height="900"
    alt="Runner crossing a mountain trail at sunrise"
  />
</picture>
```

The fallback img remains important for alternative text and browsers that do not select a source.

## 3. Image Compression and Quality

Compression is a visual trade-off. Use a representative set of images and compare:
- Perceptual quality at actual display size.
- File size.
- Decode time.
- Banding and artifacts.
- Transparency requirements.
- Metadata and color profile handling.

Avoid one universal quality setting for all images. A detailed product texture may need different settings from a blurred background.

### 3.1 Crop and resize at the source

Resizing in CSS does not reduce bytes transferred. Generate appropriately sized variants during the image pipeline or use an image CDN that transforms on demand with a safe cache key.

Avoid sending huge originals and relying on the browser to scale them down.

### 3.2 SVG optimization

Remove unnecessary metadata, editor artifacts, excessive precision, and unused definitions. Keep SVG accessible:
- Use an empty alt for decorative inline images or hide decorative SVG from assistive technology.
- Provide an accessible name for functional icons.
- Avoid embedding complex untrusted SVG content without sanitization.

## 4. Lazy Loading and Priority

### 4.1 Native lazy loading

```html
<img
  src="/images/recommendation.webp"
  loading="lazy"
  width="640"
  height="480"
  alt="Recommended travel bag"
/>
```

Lazy loading defers off-screen image requests until they approach the viewport. It can reduce initial transfer and competing requests.

Do not lazy-load the likely LCP image or other critical above-the-fold content. A browser may delay it unnecessarily. Use eager/default loading for critical media and apply priority hints selectively.

### 4.2 Fetch priority

```html
<img
  src="/images/hero.avif"
  fetchpriority="high"
  width="1600"
  height="900"
  alt="Product hero"
/>
```

Use high priority only for a small number of genuinely critical resources. Too many high-priority requests compete with one another.

### 4.3 Background images

CSS background images are appropriate for decorative imagery. They are not a substitute for meaningful content images because they do not provide ordinary alt text. If a background image is the LCP resource, ensure it is discoverable and loaded with an appropriate strategy, potentially using preload where justified.

## 5. Fonts and Typography

Fonts affect appearance, text rendering, layout, and perceived quality. Web fonts can delay text display or cause layout shifts when a fallback font is replaced.

### 5.1 Font formats and subsetting

WOFF2 is broadly preferred for modern web font delivery because of its compression and support. Subsetting can reduce payload by including only required glyphs, but language coverage and dynamic content must be considered.

Avoid creating a subset that omits characters users need. For multilingual products, build and test appropriate subsets.

### 5.2 font-display

```css
@font-face {
  font-family: "Product Sans";
  src: url("/fonts/product-sans.woff2") format("woff2");
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
}
```

Common strategies:
- `swap`: show fallback text quickly, then swap when the font loads.
- `optional`: allow the browser to decide whether to use the font based on conditions.
- `block`: briefly hide text while waiting, which can delay visible content.

Choose based on brand requirements and readability. A fallback font with similar metrics can reduce layout changes after swap.

### 5.3 Preload critical fonts carefully

```html
<link
  rel="preload"
  href="/fonts/product-sans-latin.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

Preload only fonts required for initial visible content. Incorrect CORS settings or preloading unused weights can waste bandwidth. Prefer variable fonts or a small set of weights when that reduces total payload and rendering complexity.

## 6. Video and Embedded Media

Video is expensive because of file size, decode work, and often third-party player scripts.

Best practices:
- Use a poster image so the page has a meaningful visual before playback.
- Avoid autoplay with sound.
- Use muted autoplay only when it serves a clear purpose and respects user preferences.
- Lazy-load players below the fold.
- Provide captions and transcripts where appropriate.
- Choose resolution and bitrate appropriate to viewport and network.
- Consider adaptive streaming for longer or high-quality video.
- Avoid loading a heavy third-party iframe before user intent when a facade is suitable.

Example:

```html
<video
  controls
  preload="none"
  poster="/media/demo-poster.webp"
  width="1280"
  height="720"
>
  <source src="/media/demo.webm" type="video/webm" />
  <source src="/media/demo.mp4" type="video/mp4" />
  <track
    kind="captions"
    src="/media/demo-en.vtt"
    srclang="en"
    label="English"
    default
  />
</video>
```

## 7. Layout Stability and Media

Media should reserve its final geometry before loading:
- Provide width and height attributes.
- Use CSS aspect-ratio for containers.
- Reserve ad and embed slots.
- Avoid inserting controls that push content unexpectedly.
- Ensure responsive source changes preserve the intended ratio unless art direction intentionally changes it.

```css
.media-frame {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.media-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

## 8. Image Delivery Pipeline

A production image pipeline may:
1. Accept an original upload.
2. Validate type, dimensions, and file size.
3. Strip unnecessary metadata and handle orientation.
4. Generate responsive dimensions and formats.
5. Store immutable variants.
6. Deliver through a CDN.
7. Select variants using srcset or server-side negotiation.

Use deterministic URLs and cache keys. Ensure image transformations cannot be abused to generate unbounded variants or consume excessive processing resources.

## 9. Measurement and Debugging

Inspect:
- Image transfer size and decoded dimensions.
- Candidate selected from srcset.
- Resource priority and discovery time.
- LCP element attribution.
- Font requests and font-display behavior.
- Layout shifts during media loading.
- Video and iframe network activity.
- CPU decode and rendering work for large media.

Use DevTools Network, Performance, and Rendering panels. Compare cold and warm cache conditions and representative viewport sizes.

## 10. Common Mistakes and Best Practices

**Mistakes:** sending full-resolution images to mobile; lazy-loading the hero; preloading every font weight; using background images for meaningful content; omitting dimensions; using one compression setting everywhere; loading video players immediately; ignoring captions; generating unlimited image variants.

**Best practices:** create responsive variants; select format by content; reserve layout space; prioritize only critical media; lazy-load off-screen content; subset fonts carefully; use poster images and captions; cache immutable variants; measure actual transfer and render impact.

## 11. Interview Questions and Answers

### Q1. How do srcset and sizes work?
srcset provides image candidates with width or density descriptors. sizes tells the browser the expected rendered slot width at different viewport conditions. The browser uses these with device characteristics to choose a candidate.

### Q2. When should you use picture instead of srcset?
Use picture for art direction or format selection with source conditions. Use srcset and sizes to provide resolution variants of the same visual composition.

### Q3. Should the LCP image be lazy-loaded?
Usually not. Lazy loading can delay discovery and request start. Make the critical image discoverable early and consider high fetch priority only when it is genuinely the LCP resource.

### Q4. How do images cause CLS?
If the browser does not know an image's dimensions before it loads, it may initially allocate insufficient space and then move surrounding content. Width/height attributes or aspect-ratio reserve the geometry.

### Q5. What is font-display: swap?
It allows fallback text to render while the web font loads, then swaps to the web font. It improves text availability but can cause layout changes if fallback metrics differ.

### Q6. Why subset fonts?
To reduce font transfer size by shipping only required glyphs. Subsets must preserve language coverage and handle user-generated or dynamic text correctly.

### Q7. How would you optimize a video-heavy landing page?
Use poster images, defer player scripts and below-the-fold media, avoid unnecessary autoplay, select responsive encodings, use adaptive streaming when appropriate, and provide captions. Measure LCP and resource contention.

### Q8. What is the difference between compression and responsive images?
Compression reduces bytes for an image representation. Responsive images choose a resolution suitable for the display slot and device, avoiding transfer of pixels that are not needed.

### Q9. How can a third-party video embed hurt performance?
It may load multiple scripts, styles, network connections, and tracking resources before the user plays the video. A lightweight facade can defer the player until intent.

### Q10. How do you validate an image optimization?
Compare selected source, transfer size, visual quality, decode/render behavior, LCP, and CLS under representative viewport and network conditions.

## 12. Practical Exercises

1. Generate responsive image variants and implement srcset and sizes for a product card.
2. Use picture to deliver a mobile crop and modern format with a fallback.
3. Compare LCP when the hero image is lazy-loaded versus eagerly discovered.
4. Configure a web font with preload and font-display, then inspect layout shifts.
5. Replace an eager video embed with a poster facade and measure initial page requests.
6. Build a media checklist for accessibility, responsive sizing, caching, and performance.

## Key Takeaways

- Media optimization balances quality, bytes, decode work, and discovery priority.
- Responsive images prevent oversized downloads.
- The LCP image should be discoverable early and usually should not be lazy-loaded.
- Fonts can affect both rendering and layout stability.
- Video and third-party embeds should be loaded according to user intent.
- Reserve dimensions to prevent layout shifts.

## Further Reading

- [web.dev: Optimize Images](https://web.dev/articles/fast#optimize-your-images)
- [MDN: Responsive Images](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/HTML/Multimedia_and_embedding/Responsive_images)
- [MDN: img](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img)
- [MDN: font-display](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display)
- [web.dev: Optimize Web Fonts](https://web.dev/articles/optimize-webfont-loading)
- [web.dev: Video Performance](https://web.dev/articles/video-and-source-tags)

---
**Next chapter:** Runtime Performance and Rendering Optimization.
