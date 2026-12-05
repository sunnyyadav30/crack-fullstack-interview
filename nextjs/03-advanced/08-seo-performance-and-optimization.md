# Chapter 08: SEO, Performance and Optimization

## Learning Objectives

- Define metadata for static and data-dependent routes.
- Generate canonical URLs, Open Graph metadata, sitemaps, and robots rules.
- Understand structured data and its limitations.
- Use Next.js image, font, and script features appropriately.
- Reduce client JavaScript and unnecessary hydration work.
- Explain Core Web Vitals: LCP, INP, and CLS.
- Measure performance with lab and field data.
- Build a repeatable optimization workflow and performance budget.

## 1. Search Engine Optimization Foundations

SEO helps search engines discover, understand, and represent useful pages. Technical SEO includes crawlability, status codes, canonicalization, metadata, structured data, and performance. It does not guarantee ranking; content quality, relevance, authority, and search-engine systems also matter.

For each route, consider:
- Is it public and indexable?
- Does it return the correct status code?
- Does it have a unique, descriptive title and description?
- Is its canonical URL correct?
- Are important links crawlable?
- Does the page provide useful content without requiring fragile client-only execution?

Private account pages, internal dashboards, and duplicate filter combinations generally should not be indexed.

## 2. Metadata API

Static metadata can be exported from a Server Component page or layout:

```tsx
// app/products/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Products | Example Store',
  description: 'Browse products from Example Store.',
  openGraph: {
    title: 'Products | Example Store',
    description: 'Browse products from Example Store.',
    type: 'website',
  },
};

export default function ProductsPage() {
  return <h1>Products</h1>;
}
```

For metadata that depends on route data, use `generateMetadata`:

```tsx
import type { Metadata } from 'next';
import { notFound } from 'next/navigation';

type Props = { params: Promise<{ slug: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const product = await getPublicProduct(slug);

  if (!product) return { title: 'Product not found' };

  return {
    title: `${product.name} | Example Store`,
    description: product.summary,
    alternates: {
      canonical: `https://example.com/products/${product.slug}`,
    },
    openGraph: {
      title: product.name,
      description: product.summary,
      images: [product.socialImage],
    },
  };
}

export default async function ProductPage({ params }: Props) {
  const { slug } = await params;
  const product = await getPublicProduct(slug);
  if (!product) notFound();

  return <h1>{product.name}</h1>;
}
```

Use a shared metadata base URL and canonicalization strategy. Ensure the URL is derived from trusted configuration, not an untrusted Host header.

## 3. Open Graph, Robots, Sitemap and Structured Data

### 3.1 Social metadata

Open Graph and platform-specific metadata influence how links appear when shared. Use representative images with correct dimensions and public URLs. Metadata should describe the actual page and avoid stale product information.

### 3.2 Sitemap

A `sitemap.ts` file can generate URLs for public content:

```ts
// app/sitemap.ts
import type { MetadataRoute } from 'next';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const products = await getPublishedProducts();

  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
    },
    ...products.map((product) => ({
      url: `https://example.com/products/${product.slug}`,
      lastModified: product.updatedAt,
    })),
  ];
}
```

Only include canonical, indexable URLs. Do not include private routes or infinite query combinations.

### 3.3 Robots

A `robots.ts` file can define crawler directives:

```ts
import type { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: ['/dashboard/', '/account/'],
    },
    sitemap: 'https://example.com/sitemap.xml',
  };
}
```

Robots directives are not access control. A disallowed URL can still be requested by anyone. Protect private content with authentication and authorization.

### 3.4 Structured data

Structured data (often JSON-LD) helps search engines interpret entities such as products, articles, and organizations. It must accurately represent visible page content and follow the relevant schema guidelines. It does not guarantee rich results.

Never place untrusted strings into a raw HTML script block without safe serialization/escaping.

## 4. Image Optimization

Next.js provides `next/image` to help deliver appropriately sized images and reduce layout shifts:

```tsx
import Image from 'next/image';

export function ProductHero() {
  return (
    <Image
      src="/images/product.jpg"
      alt="Blue running backpack"
      width={1200}
      height={800}
      sizes="(max-width: 768px) 100vw, 50vw"
      priority
    />
  );
}
```

Use `priority` only for the important above-the-fold image when justified by the installed version's API. Do not mark every image as priority.

For remote images, configure allowed remote sources in `next.config.ts` using the current image configuration format. Avoid overly broad remote patterns. Supply meaningful alt text for informative images and empty alt text for decorative images.

Image optimization is not a substitute for choosing the right source asset, compression format, dimensions, and loading priority.

## 5. Font and Script Optimization

### 5.1 Fonts

The `next/font` integration can self-host supported fonts and reduce external font requests:

```tsx
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
});

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

For production, choose subsets and weights intentionally. Too many font files increase transfer cost.

### 5.2 Third-party scripts

Use `next/script` and its loading strategies when integrating third-party scripts. Load noncritical scripts after the page becomes interactive or when they are needed. Audit third-party scripts because they can add network requests, CPU work, privacy concerns, and layout instability.

## 6. Reduce Client JavaScript

The most reliable first step is often to keep noninteractive UI on the server and narrow Client Component boundaries.

Other techniques include:
- Route-level and component-level code splitting.
- Dynamic imports for expensive optional widgets.
- Lazy loading below-the-fold content when appropriate.
- Removing unused dependencies.
- Avoiding large general-purpose libraries for small tasks.
- Virtualizing very long lists.
- Profiling before adding memoization.

React `memo`, `useMemo`, and `useCallback` can reduce work in specific situations, but they add complexity and are not automatic performance improvements. Use the React Profiler and browser performance tools to identify real bottlenecks. If React Compiler is enabled in the project, understand which optimizations it performs and avoid cargo-culting manual memoization.

## 7. Core Web Vitals

| Metric | What it measures | Practical focus |
|---|---|---|
| LCP (Largest Contentful Paint) | Loading performance of the largest visible content element | Optimize server response, hero image, fonts, and critical resources |
| INP (Interaction to Next Paint) | Responsiveness to user interactions | Reduce long tasks, expensive handlers, and main-thread work |
| CLS (Cumulative Layout Shift) | Unexpected layout movement | Reserve image/ad dimensions, avoid late layout changes, manage fonts |

Current good thresholds commonly used by web.dev are:
- LCP: 2.5 seconds or less.
- INP: 200 milliseconds or less.
- CLS: 0.1 or less.

Evaluate at the 75th percentile of real user experiences where field data is available. These thresholds are guidance, not a guarantee of ranking.

## 8. Lab vs Field Measurement

**Lab tools** such as Lighthouse and browser DevTools provide repeatable controlled tests. They help identify bottlenecks and compare changes.

**Field data** reflects actual devices, networks, geography, and user behavior. It reveals performance experienced by real users.

Use both:
1. Establish a baseline.
2. Identify the largest measured bottleneck.
3. Change one major factor.
4. Re-test under comparable conditions.
5. Monitor field metrics after release.

A high Lighthouse score does not prove every user has a fast experience.

## 9. Performance Architecture

```mermaid
flowchart TD
  A[User navigation] --> B[Network and server response]
  B --> C[HTML and critical resources]
  C --> D[Render largest content]
  D --> E[Load interactive JavaScript]
  E --> F[User interaction]
  F --> G[Measure field experience]
```

Investigate the stage that dominates the user-visible delay:
- Slow TTFB may indicate server, database, cache, or network latency.
- Slow LCP may indicate a late hero image, blocked rendering, or slow response.
- Poor INP may indicate heavy JavaScript or expensive event handlers.
- High CLS may indicate missing dimensions or late content insertion.

## 10. Best Practices and Common Mistakes

**Best practices**
1. Give every public page unique, accurate metadata.
2. Use canonical URLs and index only useful public pages.
3. Generate sitemap entries from published content.
4. Treat robots rules as crawler guidance, not security.
5. Use responsive images with dimensions and appropriate priority.
6. Keep client bundles small and measure hydration cost.
7. Load third-party scripts only when needed.
8. Monitor Core Web Vitals using field data.
9. Set performance budgets for JavaScript, images, and key user journeys.
10. Re-measure after every optimization.

**Common mistakes**
- Duplicating titles/descriptions across every route.
- Generating canonical URLs from untrusted request headers.
- Assuming robots.txt protects private pages.
- Marking every image as priority.
- Omitting image dimensions and causing layout shifts.
- Loading analytics/chat/video scripts synchronously without need.
- Adding memoization without profiling.
- Optimizing Lighthouse while ignoring field metrics.

## 11. Interview Questions and Answers

### 1. What is the Metadata API?
Next.js provides metadata exports and `generateMetadata` to define page metadata such as title, description, canonical links, and social previews. Static metadata is suitable for constant values; generated metadata is useful when it depends on route data.

### 2. When should you use generateMetadata?
When metadata depends on route parameters, fetched content, or other server-side information. Ensure the data lookup is efficient and that missing resources have appropriate metadata/status behavior.

### 3. What is a canonical URL?
A preferred URL for a page when equivalent or duplicate URLs exist. It helps search engines consolidate signals. It should point to the correct public canonical page, not an arbitrary redirect or private route.

### 4. What does next/image provide?
An image component integrated with Next.js image optimization and responsive delivery capabilities. It helps manage dimensions, sizing, and loading behavior but does not remove the need to select suitable assets and alt text.

### 5. Why use next/font?
It integrates font loading with the framework and can self-host fonts, reducing external requests and improving control over font delivery. Select only the weights and subsets needed.

### 6. What is LCP?
Largest Contentful Paint measures when the largest content element in the viewport is rendered. Improve it by reducing server latency, optimizing the hero resource, and avoiding render-blocking work.

### 7. What is INP?
Interaction to Next Paint measures responsiveness across user interactions. Long JavaScript tasks and expensive handlers can worsen it.

### 8. What is CLS?
Cumulative Layout Shift measures unexpected movement of visible page content. Reserve dimensions for images and embeds and avoid injecting content above existing content without space.

### 9. Do Server Components eliminate all client JavaScript?
No. Client Components, event handling, and framework runtime code still require browser JavaScript. Server Components can reduce the amount of application code shipped to the browser.

### 10. What is the difference between lab and field data?
Lab data comes from controlled synthetic tests; field data comes from real user experiences. Lab data helps reproduce issues, while field data reveals actual device and network variability.

### 11. How would you improve a slow product page?
Measure TTFB, LCP, INP, bundle size, and backend dependencies. Optimize the measured bottleneck: cache suitable public data, reduce server waterfalls, optimize the hero image, defer noncritical scripts, and isolate interactive client code.

### 12. Does structured data guarantee a rich result?
No. It helps search engines understand content and may make a page eligible for certain rich results, but eligibility and display are controlled by search engines and their guidelines.

## 12. Practical Exercises

1. Add unique static metadata to the home and catalogue pages.
2. Add `generateMetadata` to a dynamic product route, including a canonical URL.
3. Generate a sitemap containing only published public products.
4. Configure robots rules and explain why they do not secure private routes.
5. Replace a plain hero image with `next/image`; compare layout shift and loading behavior.
6. Load a third-party analytics script using an appropriate strategy and measure its impact.
7. Record baseline LCP, INP, CLS, and JavaScript bundle size, then optimize one bottleneck.
8. Add a performance budget to CI or a documented release checklist.

## Key Takeaways

- SEO requires crawlable, useful content and correct technical metadata.
- Metadata can be static or generated from server data.
- Sitemaps and robots rules support crawlers; they do not provide access control.
- Image, font, and script delivery can affect performance and layout stability.
- Narrow client boundaries reduce unnecessary browser work.
- LCP, INP, and CLS measure different parts of user experience.
- Use lab and field data together and optimize measured bottlenecks.

## Further Reading

- [Next.js Metadata](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- [Next.js Image](https://nextjs.org/docs/app/api-reference/components/image)
- [Next.js Font](https://nextjs.org/docs/app/api-reference/components/font)
- [Next.js Script](https://nextjs.org/docs/app/api-reference/components/script)
- [Web Vitals](https://web.dev/articles/vitals)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/)
- [Google Search Central](https://developers.google.com/search/docs)
