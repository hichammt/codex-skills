# SEO Skill

## Purpose

This skill governs technical SEO and on-page search implementation for public-facing sites.

It covers:

- crawlability
- indexation
- metadata
- structured data
- URL hygiene
- internal linking
- SEO-impacting performance
- content architecture
- canonicalization
- redirect discipline

Use this skill to make public content discoverable, understandable, and technically eligible for search performance.

This skill is not a keyword stuffing guide.

It is an implementation discipline.

## What This Skill Owns

This skill owns decisions about:

- title tags
- meta descriptions
- heading structure
- canonical tags
- sitemap and robots rules
- schema markup
- URL structure
- public page indexability
- internal linking depth
- Core Web Vitals targets where they intersect with discoverability

This skill does not own:

- private app UX
- backend-only services
- internal admin tools
- brand copy strategy in the abstract

## When to Use

Use this skill when:

- the site is public
- organic traffic matters
- search visibility matters
- the project includes landing pages, blog content, product pages, or category pages
- metadata or schema is missing or wrong
- crawlability is in question
- page performance affects search outcomes
- a CMS or content system needs SEO guardrails

Typical project matches:

- marketing site
- blog
- content hub
- e-commerce store
- portfolio with discoverability goals
- public docs site

## When NOT to Use

Skip or minimize this skill when:

- the product surface is private
- the project is an internal tool
- the work is API-only
- the page is behind authentication
- the current task has no public discoverability implications

Do not activate this skill just because a site is web-based.

SEO exists only where public discovery matters.

## Operating Posture

Default posture:

- make every public page understandable to crawlers
- keep structure clean
- keep metadata unique
- keep URLs stable
- keep content reachable
- keep performance within healthy thresholds
- use schema to clarify, not to spam

SEO should align with product structure, not fight it.

## Core SEO Rules

### 1. One H1 Per Page, Always

Each page must have one clear top-level heading.

Rules:

- the H1 should reflect the page topic
- it should not be hidden unless there is a strong reason
- it should align with the title tag without being a duplicate by force

Do not use multiple H1s just because a design system makes it easy.

### 2. Title Tags Must Be Specific and Keyword-First

Target:

- `50-60` characters when practical

Rules:

- place the primary topic early
- keep titles unique
- keep them readable to humans
- append the brand when it adds value

Bad:

- `Home | Company`

Better:

- `Cloud Cost Monitoring for Small Teams | Acme`

### 3. Meta Descriptions Must Be Action-Oriented

Target:

- `150-160` characters when practical

Rules:

- describe what the page offers
- include a useful reason to click
- avoid duplication across pages
- do not treat this as keyword stuffing space

### 4. Canonical Tags Must Exist on Duplicate-Prone Pages

Required for:

- paginated collections
- filtered or sorted pages
- duplicate content surfaces
- parameterized URLs

Rules:

- canonical to the preferred URL
- do not canonical everything to the home page
- do not canonical pages away if they should rank independently

### 5. `robots.txt` and `sitemap.xml` Are Required on Public Sites

Rules:

- `robots.txt` should block only what truly should not be crawled
- do not block CSS or JS needed for rendering
- sitemap entries should include indexable canonical URLs only
- keep sitemaps current

### 6. Structured Data Must Use JSON-LD

Use JSON-LD instead of Microdata whenever possible.

Rules:

- match the visible page content
- do not fabricate reviews, prices, or business details
- validate the schema
- choose schema types that reflect the actual page

### 7. Core Web Vitals Targets Matter

Targets:

- `LCP < 2.5s`
- `FID < 100ms`
- `CLS < 0.1`

In modern tooling, also track:

- `INP`

Rules:

- do not sacrifice structure for animation
- compress media
- keep above-the-fold content fast
- reduce blocking script and font overhead

### 8. Internal Linking Must Keep Every Page Within 3 Clicks

Rules:

- no important page should be orphaned
- major content hubs should link downward clearly
- related content should connect laterally
- pagination and breadcrumbs should support discovery

### 9. Image Alt Text Must Be Descriptive and Keyword-Aware

Rules:

- describe the image if it adds meaning
- use keywords only when naturally true
- never stuff keywords into alt text
- decorative images should have empty alt text

### 10. URL Structure Must Be Clean

Rules:

- lowercase only
- hyphen-separated words
- stable slugs
- no unnecessary parameters
- no meaningless IDs in public URLs when avoidable

Prefer:

- `/blog/technical-seo-checklist`

Avoid:

- `/Blog?id=492&ref=nav`

## Site Architecture Rules

Public site structure should help both users and crawlers.

Rules:

- keep primary navigation clear
- keep taxonomy stable
- avoid duplicate archive structures
- group content by topic intentionally
- use breadcrumbs where depth exceeds one level

For blogs:

- posts should live under a consistent path
- categories should be deliberate, not exploded into dozens of thin pages
- tag pages should exist only if curated

For e-commerce:

- categories must have unique intent
- product pages should live at canonical product URLs
- faceted navigation must not create crawl waste

## Crawl and Indexation Rules

Every public page should be classified as:

- indexable
- crawlable but not indexable
- blocked

Rules:

- noindex pages should not accidentally appear in sitemap
- search-result pages are usually not index targets
- private or thin utility pages should not compete in index
- staging environments must never be indexable

Check for:

- accidental `noindex`
- accidental robots blocking
- duplicated canonical signals
- conflicting redirect and canonical behavior

## Metadata Rules

Every public page should have:

- unique title tag
- unique meta description
- canonical URL
- social preview metadata
- meaningful H1

Open Graph minimum:

- `og:title`
- `og:description`
- `og:type`
- `og:url`
- `og:image`

Twitter Card minimum:

- `twitter:card`
- `twitter:title`
- `twitter:description`
- `twitter:image`

## Heading Structure Rules

Rules:

- one H1
- descending semantic hierarchy
- no heading jumps for purely visual reasons
- headings should summarize the section honestly

Do not use headings just to make text look large.

## Content Rules With SEO Implications

SEO-friendly content structure should:

- answer the primary query clearly
- surface the important information early
- use descriptive subheadings
- avoid thin duplicate pages
- avoid doorway-page behavior

If multiple pages target the same intent, consolidate or differentiate them clearly.

## Performance Rules With SEO Impact

SEO and performance are linked on public sites.

Rules:

- compress hero media
- preload only critical assets
- lazy load below-the-fold images
- serve appropriately sized images
- reduce JavaScript for content pages
- avoid layout shift from ads, embeds, and fonts
- prefer server-rendered or statically rendered content when appropriate

For content pages, do not ship app-like client bundles without a reason.

## Internal Linking Rules

Every important page should have:

- at least one path from primary navigation, hub pages, or cross-links
- contextual links from related content
- descriptive anchor text

Avoid:

- generic anchor text everywhere
- orphan pages
- links that only exist in XML sitemap

## Redirect Rules

Redirects should preserve authority without creating chains.

Rules:

- use `301` for permanent moves
- keep chains to `1` hop maximum
- update internal links to point directly at the final URL
- remove legacy loops and dead targets

Do not leave migration clutter indefinitely.

## Canonicalization Rules

Use canonical tags when there are multiple accessible versions of substantially the same page.

Common cases:

- trailing slash variations
- sorting parameters
- print variations
- duplicate product URLs from category paths

Rules:

- canonicalize to the preferred indexable page
- do not point canonicals at redirected URLs
- make canonicals absolute when possible

## Technical SEO Checklist

- [ ] All public pages have unique title tags.
- [ ] All public pages have unique meta descriptions.
- [ ] Each public page has exactly one H1.
- [ ] Canonical URLs are set correctly.
- [ ] Open Graph tags are present.
- [ ] Twitter Card tags are present.
- [ ] Structured data is present where appropriate and validated.
- [ ] `robots.txt` exists and is intentional.
- [ ] `sitemap.xml` exists and includes canonical indexable URLs only.
- [ ] No broken internal links remain.
- [ ] A helpful `404` page exists.
- [ ] Redirect chains are no longer than `1` hop.
- [ ] HTTPS is enforced.
- [ ] HSTS is configured where appropriate.
- [ ] Public pages pass Google mobile-friendly criteria.
- [ ] Lighthouse mobile performance score is greater than `90` where the project scope supports that target.
- [ ] Important pages are reachable within `3` clicks.
- [ ] Orphan pages have been eliminated or justified.
- [ ] Images use descriptive alt text where meaningful.
- [ ] URL structures are lowercase and hyphenated.

## Structured Data Pattern: WebSite with SearchAction

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Acme Docs",
  "url": "https://www.acme.com/",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://www.acme.com/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
</script>
```

Use when:

- the site has real on-site search
- the search endpoint is public and stable

## Structured Data Pattern: Article / BlogPosting

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "Technical SEO Checklist for Product Teams",
  "description": "A practical checklist for improving crawlability, metadata, schema, and Core Web Vitals.",
  "image": "https://www.acme.com/images/blog/technical-seo-checklist-cover.webp",
  "author": {
    "@type": "Person",
    "name": "Jordan Lee"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Acme",
    "logo": {
      "@type": "ImageObject",
      "url": "https://www.acme.com/images/logo.png"
    }
  },
  "datePublished": "2026-03-31",
  "dateModified": "2026-03-31",
  "mainEntityOfPage": "https://www.acme.com/blog/technical-seo-checklist"
}
</script>
```

Use when:

- the page is an article, post, or editorial resource

## Structured Data Pattern: Product

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Trail Pack 24L",
  "image": [
    "https://www.acme.com/images/products/trail-pack-24l-front.webp",
    "https://www.acme.com/images/products/trail-pack-24l-side.webp"
  ],
  "description": "A lightweight 24-liter daypack with weather-resistant fabric and modular internal pockets.",
  "sku": "TP24-OLV",
  "brand": {
    "@type": "Brand",
    "name": "Acme Outdoor"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://www.acme.com/products/trail-pack-24l",
    "priceCurrency": "USD",
    "price": "129.00",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  }
}
</script>
```

Use when:

- the page is a product detail page with real offer data

## Structured Data Pattern: LocalBusiness

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Acme Dental Studio",
  "image": "https://www.acme.com/images/clinic-front.webp",
  "url": "https://www.acme.com/",
  "telephone": "+1-555-010-0100",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "100 Main Street",
    "addressLocality": "Austin",
    "addressRegion": "TX",
    "postalCode": "78701",
    "addressCountry": "US"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "17:00"
    }
  ]
}
</script>
```

Use when:

- the page represents a real location-based business

## Structured Data Pattern: BreadcrumbList

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Blog",
      "item": "https://www.acme.com/blog"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "SEO",
      "item": "https://www.acme.com/blog/category/seo"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Technical SEO Checklist"
    }
  ]
}
</script>
```

Use when:

- the site has logical hierarchy beyond a flat route list

## Social Metadata Pattern

```html
<meta property="og:type" content="article" />
<meta property="og:title" content="Technical SEO Checklist for Product Teams" />
<meta property="og:description" content="Improve crawlability, metadata, schema, and performance with a practical implementation checklist." />
<meta property="og:url" content="https://www.acme.com/blog/technical-seo-checklist" />
<meta property="og:image" content="https://www.acme.com/images/blog/technical-seo-checklist-cover.webp" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="Technical SEO Checklist for Product Teams" />
<meta name="twitter:description" content="Improve crawlability, metadata, schema, and performance with a practical implementation checklist." />
<meta name="twitter:image" content="https://www.acme.com/images/blog/technical-seo-checklist-cover.webp" />
```

## Common SEO Mistakes to Avoid

- Applying SEO rules to private authenticated pages.
- Reusing the same title tag across many pages.
- Shipping duplicate meta descriptions site-wide.
- Having multiple H1s because of component defaults.
- Blocking critical assets in `robots.txt`.
- Publishing thin category or tag pages with no unique value.
- Leaving orphan pages only reachable from search or sitemap.
- Using parameter-heavy URLs as canonical public URLs.
- Adding schema that does not match visible content.
- Forgetting canonical tags on duplicate-prone collections.
- Creating redirect chains during migrations.
- Letting staging or preview environments become indexable.
- Using giant client-side bundles on simple content pages.
- Stuffing keywords into alt text or headings.
- Treating social metadata as optional on public pages.

## Review Questions

Before shipping a public page, ask:

- does this page deserve to be indexed
- is the canonical URL clear
- is the primary topic obvious from the title and H1
- can a crawler reach this page easily
- does the page link back into the broader site structure
- are metadata and schema truthful
- is performance good enough on mobile

## Output Expectations

Final SEO implementation produced under this skill should:

- make every public page structurally clear
- provide unique metadata
- maintain clean canonical signals
- expose useful structured data
- keep public pages reachable and indexable where intended
- avoid crawl waste
- support strong mobile performance
- align content hierarchy with search intent

## Done Criteria

This skill has been applied well when:

- search-critical pages are technically healthy
- metadata is unique and intentional
- schema is valid and truthful
- indexation behavior is explicit
- internal linking supports discovery
- performance does not sabotage visibility

That is the standard.
