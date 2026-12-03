# Silverstripe Schema Manager

Structured data for **Silverstripe CMS 5 and 6**, combining automatic site and page metadata with optional, content-specific Schema.org entities.

Schema Manager produces a linked JSON-LD `@graph` and inserts it into the page's `<head>` automatically. It provides a consistent way to describe your organisation, website and content to search engines, without requiring changes to your templates.

## Installation

```bash
composer require dorsetdigital/silverstripe-schema-manager
vendor/bin/sake dev/build flush=1
```

Requires PHP 8.1+ for CMS 5 or PHP 8.3+ for CMS 6.

## What happens automatically?

On standard Silverstripe pages, Schema Manager provides:

- **Organization** — details of your organisation, managed through SiteConfig.
- **WebSite** — the website and its relationship to the organisation.
- **WebPage** — page URL, title, description and available publication metadata.
- **BreadcrumbList** — the page's position in the site hierarchy.

These entities are linked together using stable identifiers and rendered as a single JSON-LD graph. **No template changes or additional PHP are required.**

Automatic organisation, website, webpage and breadcrumb output can each be enabled or disabled independently. See [Site schema](docs/site-schema.md) and [Breadcrumbs](docs/breadcrumbs.md).

## Pages and their content

The automatic `WebPage` describes **the page being viewed**. Other entities describe **what is on that page**.

- **Adding content**, such as a `Product`, `Service` or `BlogPosting`, normally means keeping the `WebPage` and linking its main content to it.
- **Using a more specific page type**, such as `CollectionPage`, means changing the existing page entity's type while **preserving its `@id`**. It does not mean creating a second, unrelated page entity.

Most integrations only need the first approach. See [WebPage and page types](docs/web-page.md) for examples and [Entity relationships](docs/schema-entities.md#page-entities-and-content-entities) for guidance.

## Supported schema types

Beyond the automatically generated entities, the module provides builders and integrations for:

| Schema.org type | Documentation |
| --- | --- |
| Organization and WebSite | [Site schema](docs/site-schema.md) |
| WebPage | [WebPage builder](docs/web-page.md) |
| BreadcrumbList | [Breadcrumbs](docs/breadcrumbs.md) |
| FAQPage | [FAQs](docs/faq.md) |
| ImageGallery | [Image galleries](docs/image-gallery.md) |
| VideoObject | [Videos (YouTube and Vimeo)](docs/video-object.md) |
| ItemList | [Content lists](docs/item-list.md) |
| CollectionPage, RealEstateListing, Accommodation and Offer | [Property listings and real estate](docs/real-estate.md) |
| Product | [Products](docs/product.md) |
| Service | [Services](docs/service.md) |
| JobPosting | [Job postings](docs/job-posting.md) |
| BlogPosting | [Blog integration](docs/blog-posting.md) |
| Event | [Events](docs/event.md) |
| Person | [People](docs/person.md) |
| LocalBusiness | [Local businesses](docs/local-business.md) |
| Review and Rating | [Reviews and ratings](docs/review.md) |
| AggregateRating | [Aggregate ratings](docs/aggregate-rating.md) |
| Quotation | [Quotations](docs/quotation.md) |

## Additional functionality

**CMS page annotations:** Editors can add structured data to individual pages through a Schema tab. Built-in annotations cover Event and Service; developers can configure additional definitions. [Read the page annotation guide](docs/page-annotations.md).

**FAQ aggregation:** Questions from multiple sections can be combined into a single FAQPage entity for the page. [Read the FAQ guide](docs/faq.md).

**Optional Blog integration:** Projects using `silverstripe/blog` can opt in to automatic BlogPosting output. [Read the Blog guide](docs/blog-posting.md).

**Developer integrations:** Register custom entities, link them to pages or existing site entities, and extend the generated graph through hooks. [Working with schema entities](docs/schema-entities.md) · [Developer API reference](docs/developer-api.md).

## License

BSD 3-Clause License.

## Public site URL for headless builds

Schema Manager normally uses Silverstripe's own absolute URL for generated
schema IDs, website/page links, breadcrumbs and content annotations.

For headless/static sites served from a different domain, set
`SCHEMA_PUBLIC_URL` in the **Silverstripe application's environment**:

```dotenv
SCHEMA_PUBLIC_URL=https://www.example.com
```

Schema Manager reads this value directly through Silverstripe's
`Environment::getEnv()`. When set, internally generated site/page URLs and
schema IDs use the specified public origin. When unset, existing Silverstripe
URL behaviour is unchanged. External third-party links are not rewritten.

The value must be an HTTP(S) origin (optionally ending in `/`), without
a path, query or fragment. No YAML or Injector configuration is required.

This controls URL generation, **not file publication**. If a schema image
such as an organisation logo is hosted only in Silverstripe's asset storage,
ensure it is also available at the resulting public URL, or handle that asset
separately in the site build.
