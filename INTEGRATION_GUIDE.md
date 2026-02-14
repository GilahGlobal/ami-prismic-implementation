# Prismic CMS + Next.js Integration Guide
## African Music Icon Awards (AMIA) Platform

> **Complete guide for integrating Prismic CMS with the Next.js version of the AMIA Awards platform with full multilingual support (EN/FR/ES)**

---

## Table of Contents

1. [Project Setup](#1-project-setup)
2. [Repository Creation & Configuration](#2-repository-creation--configuration)
3. [Custom Types & Slices](#3-custom-types--slices)
4. [Content Entry & Management](#4-content-entry--management)
5. [Fetching Content in Next.js](#5-fetching-content-in-nextjs)
6. [Dynamic Pages](#6-dynamic-pages)
7. [Slices Rendering](#7-slices-rendering)
8. [Preview & Drafts](#8-preview--drafts)
9. [SEO & Metadata](#9-seo--metadata)
10. [Best Practices](#10-best-practices)

---

## 1. Project Setup

### 1.1 Install Required Packages

```bash
npm install @prismicio/client @prismicio/react @prismicio/next
npm install --save-dev @slicemachine/adapter-next slice-machine-ui
```

### 1.2 Initialize Slice Machine

```bash
npx @slicemachine/init@latest
```

During setup, you'll be prompted to:
- Create or connect to a Prismic repository
- Choose your framework (Next.js)
- Set up the development environment

### 1.3 Folder Structure

```
nextjs-amia-awards/
├── app/                          # Next.js 13+ App Router
│   ├── [lang]/                   # Language-based routing
│   │   ├── page.tsx              # Homepage
│   │   ├── awards/
│   │   │   ├── about/page.tsx
│   │   │   ├── categories/page.tsx
│   │   │   ├── judging-criteria/page.tsx
│   │   │   └── ...
│   │   ├── database/
│   │   ├── nominations/
│   │   ├── winners/
│   │   ├── live/
│   │   ├── news/
│   │   ├── rules/
│   │   ├── jury/
│   │   └── contact/
│   ├── api/
│   │   ├── preview/route.ts     # Preview API
│   │   └── exit-preview/route.ts
│   └── layout.tsx
├── prismicio.ts                  # Prismic client config
├── prismicio-types.d.ts          # Auto-generated types
├── slices/                       # Slice components
│   ├── HeroSection/
│   ├── TextBlock/
│   ├── ImageGallery/
│   ├── CTABanner/
│   ├── FeatureGrid/
│   ├── TestimonialSlider/
│   ├── CountdownTimer/
│   ├── NomineeShowcase/
│   ├── WinnerCard/
│   ├── NewsGrid/
│   ├── VideoPlayer/
│   ├── StatisticsBar/
│   ├── PartnerLogos/
│   └── index.ts
├── customtypes/                  # Custom type definitions
│   ├── homepage/
│   ├── awards_page/
│   ├── database_page/
│   ├── nomination_page/
│   └── ...
├── lib/
│   ├── prismic.ts               # Helper functions
│   └── locales.ts               # Language config
└── slice-simulator.tsx          # Slice development
```

### 1.4 Environment Variables

Create `.env.local`:

```env
# Prismic Repository
PRISMIC_REPOSITORY_NAME=amia-awards
NEXT_PUBLIC_PRISMIC_ENVIRONMENT=production

# API Keys
PRISMIC_API_TOKEN=your-prismic-permanent-api-token
NEXT_PUBLIC_PRISMIC_ACCESS_TOKEN=your-public-token

# Preview Secret
PRISMIC_PREVIEW_SECRET=your-random-secret-string
```

### 1.5 Prismic Client Configuration

Create `prismicio.ts`:

```typescript
import * as prismic from '@prismicio/client';
import * as prismicNext from '@prismicio/next';
import config from './slicemachine.config.json';

/**
 * The project's Prismic repository name.
 */
export const repositoryName =
  process.env.PRISMIC_REPOSITORY_NAME || config.repositoryName;

/**
 * A list of Route Resolver objects that define how a document's `url` field is resolved.
 */
const routes: prismic.ClientConfig['routes'] = [
  // Homepage
  {
    type: 'homepage',
    path: '/:lang',
  },
  // Awards Pages
  {
    type: 'awards_page',
    path: '/:lang/awards/:uid',
  },
  // Database Pages
  {
    type: 'database_page',
    path: '/:lang/database/:uid',
  },
  // Nominations Pages
  {
    type: 'nomination_page',
    path: '/:lang/nominations/:uid',
  },
  // Winners Pages
  {
    type: 'winner_page',
    path: '/:lang/winners/:uid',
  },
  // Live Pages
  {
    type: 'live_page',
    path: '/:lang/live/:uid',
  },
  // News Pages
  {
    type: 'news_page',
    path: '/:lang/news/:uid',
  },
  {
    type: 'news_article',
    path: '/:lang/news/:uid',
  },
  // Rules Pages
  {
    type: 'rules_page',
    path: '/:lang/rules/:uid',
  },
  // Jury Pages
  {
    type: 'jury_page',
    path: '/:lang/jury/:uid',
  },
  // Contact Pages
  {
    type: 'contact_page',
    path: '/:lang/contact/:uid',
  },
];

/**
 * Creates a Prismic client for the project's repository.
 */
export const createClient = (config: prismicNext.CreateClientConfig = {}) => {
  const client = prismic.createClient(repositoryName, {
    routes,
    accessToken: process.env.PRISMIC_API_TOKEN,
    ...config,
  });

  prismicNext.enableAutoPreviews({
    client,
    previewData: config.previewData,
    req: config.req,
  });

  return client;
};
```

### 1.6 Language Configuration

Create `lib/locales.ts`:

```typescript
export const locales = ['en', 'fr', 'es'] as const;
export type Locale = (typeof locales)[number];

export const defaultLocale: Locale = 'en';

export const localeLabels: Record<Locale, string> = {
  en: 'English',
  fr: 'Français',
  es: 'Español',
};

export const localeFlags: Record<Locale, string> = {
  en: '🇬🇧',
  fr: '🇫🇷',
  es: '🇪🇸',
};

/**
 * Maps Next.js locale to Prismic locale format
 */
export function getPrismicLocale(locale: Locale): string {
  const localeMap: Record<Locale, string> = {
    en: 'en-us',
    fr: 'fr-fr',
    es: 'es-es',
  };
  return localeMap[locale];
}
```

---

## 2. Repository Creation & Configuration

### 2.1 Create Prismic Repository

1. Go to [prismic.io](https://prismic.io)
2. Click "Create a repository"
3. Name it: `amia-awards`
4. Select "Blank project"

### 2.2 Configure Locales

**In Prismic Dashboard:**

1. Go to **Settings** → **Translations and locales**
2. Set default locale: **English (United States)** → `en-us`
3. Add locales:
   - French (France) → `fr-fr`
   - Spanish (Spain) → `es-es`

**Locale Configuration:**

```json
{
  "default": "en-us",
  "locales": [
    {
      "id": "en-us",
      "name": "English (United States)",
      "lang": "en"
    },
    {
      "id": "fr-fr",
      "name": "French (France)",
      "lang": "fr"
    },
    {
      "id": "es-es",
      "name": "Spanish (Spain)",
      "lang": "es"
    }
  ]
}
```

### 2.3 Configure Repository Settings

**In Prismic Dashboard:**

1. **Settings** → **API & Security**
   - Generate a permanent access token
   - Add it to `.env.local` as `PRISMIC_API_TOKEN`

2. **Settings** → **Previews**
   - Add preview URL: `http://localhost:3000/api/preview`
   - Production URL: `https://your-domain.com/api/preview`

3. **Settings** → **Custom Types**
   - This is where you'll manage all custom types (automated via Slice Machine)

---

## 3. Custom Types & Slices

### 3.1 Custom Type: Homepage

**File:** `customtypes/homepage/index.json`

```json
{
  "id": "homepage",
  "label": "Homepage",
  "format": "page",
  "repeatable": false,
  "status": true,
  "json": {
    "Main": {
      "uid": {
        "type": "UID",
        "config": {
          "label": "UID",
          "placeholder": "homepage"
        }
      },
      "title": {
        "type": "Text",
        "config": {
          "label": "Page Title",
          "placeholder": "African Music Icon Awards"
        }
      },
      "meta_title": {
        "type": "Text",
        "config": {
          "label": "Meta Title",
          "placeholder": "SEO Title"
        }
      },
      "meta_description": {
        "type": "Text",
        "config": {
          "label": "Meta Description",
          "placeholder": "SEO Description"
        }
      },
      "meta_image": {
        "type": "Image",
        "config": {
          "label": "Meta Image",
          "constraint": {
            "width": 1200,
            "height": 630
          }
        }
      },
      "slices": {
        "type": "Slices",
        "fieldset": "Slice Zone",
        "config": {
          "choices": {
            "hero_section": {
              "type": "SharedSlice"
            },
            "countdown_timer": {
              "type": "SharedSlice"
            },
            "featured_nominees": {
              "type": "SharedSlice"
            },
            "categories_preview": {
              "type": "SharedSlice"
            },
            "hall_of_fame": {
              "type": "SharedSlice"
            },
            "video_highlights": {
              "type": "SharedSlice"
            },
            "news_grid": {
              "type": "SharedSlice"
            },
            "statistics_bar": {
              "type": "SharedSlice"
            },
            "partner_logos": {
              "type": "SharedSlice"
            },
            "cta_banner": {
              "type": "SharedSlice"
            }
          }
        }
      }
    }
  }
}
```

### 3.2 Custom Type: Awards Pages

**File:** `customtypes/awards_page/index.json`

```json
{
  "id": "awards_page",
  "label": "Awards Page",
  "format": "page",
  "repeatable": true,
  "status": true,
  "json": {
    "Main": {
      "uid": {
        "type": "UID",
        "config": {
          "label": "UID",
          "placeholder": "about | categories | judging-criteria | ceremony | programmes"
        }
      },
      "page_type": {
        "type": "Select",
        "config": {
          "label": "Page Type",
          "options": [
            "about",
            "categories",
            "judging-criteria",
            "ceremony",
            "programmes"
          ],
          "default_value": "about"
        }
      },
      "title": {
        "type": "Text",
        "config": {
          "label": "Page Title"
        }
      },
      "subtitle": {
        "type": "Text",
        "config": {
          "label": "Subtitle"
        }
      },
      "meta_title": {
        "type": "Text",
        "config": {
          "label": "Meta Title"
        }
      },
      "meta_description": {
        "type": "Text",
        "config": {
          "label": "Meta Description"
        }
      },
      "meta_image": {
        "type": "Image",
        "config": {
          "label": "Meta Image"
        }
      },
      "slices": {
        "type": "Slices",
        "fieldset": "Slice Zone",
        "config": {
          "choices": {
            "text_block": {
              "type": "SharedSlice"
            },
            "image_section": {
              "type": "SharedSlice"
            },
            "category_grid": {
              "type": "SharedSlice"
            },
            "timeline": {
              "type": "SharedSlice"
            },
            "feature_grid": {
              "type": "SharedSlice"
            },
            "cta_banner": {
              "type": "SharedSlice"
            },
            "accordion": {
              "type": "SharedSlice"
            }
          }
        }
      }
    }
  }
}
```

### 3.3 Custom Type: Database Pages

**File:** `customtypes/database_page/index.json`

```json
{
  "id": "database_page",
  "label": "Database Page",
  "format": "page",
  "repeatable": true,
  "status": true,
  "json": {
    "Main": {
      "uid": {
        "type": "UID",
        "config": {
          "label": "UID",
          "placeholder": "icons | winners-nominees | by-country | by-genre | search"
        }
      },
      "page_type": {
        "type": "Select",
        "config": {
          "label": "Page Type",
          "options": [
            "icons",
            "winners-nominees",
            "by-country",
            "by-genre",
            "search"
          ]
        }
      },
      "title": {
        "type": "Text",
        "config": {
          "label": "Page Title"
        }
      },
      "description": {
        "type": "RichText",
        "config": {
          "label": "Description"
        }
      },
      "meta_title": {
        "type": "Text",
        "config": {
          "label": "Meta Title"
        }
      },
      "meta_description": {
        "type": "Text",
        "config": {
          "label": "Meta Description"
        }
      },
      "slices": {
        "type": "Slices",
        "fieldset": "Slice Zone",
        "config": {
          "choices": {
            "search_filter": {
              "type": "SharedSlice"
            },
            "artist_grid": {
              "type": "SharedSlice"
            },
            "winner_showcase": {
              "type": "SharedSlice"
            },
            "country_selector": {
              "type": "SharedSlice"
            },
            "genre_filter": {
              "type": "SharedSlice"
            }
          }
        }
      }
    }
  }
}
```

### 3.4 Custom Type: News Article

**File:** `customtypes/news_article/index.json`

```json
{
  "id": "news_article",
  "label": "News Article",
  "format": "page",
  "repeatable": true,
  "status": true,
  "json": {
    "Main": {
      "uid": {
        "type": "UID",
        "config": {
          "label": "UID"
        }
      },
      "title": {
        "type": "Text",
        "config": {
          "label": "Article Title"
        }
      },
      "excerpt": {
        "type": "Text",
        "config": {
          "label": "Excerpt"
        }
      },
      "featured_image": {
        "type": "Image",
        "config": {
          "label": "Featured Image"
        }
      },
      "author": {
        "type": "Text",
        "config": {
          "label": "Author"
        }
      },
      "publish_date": {
        "type": "Date",
        "config": {
          "label": "Publish Date"
        }
      },
      "category": {
        "type": "Select",
        "config": {
          "label": "Category",
          "options": [
            "Latest News",
            "Press Release",
            "Announcements",
            "Behind the Scenes",
            "Interviews"
          ]
        }
      },
      "tags": {
        "type": "Text",
        "config": {
          "label": "Tags (comma separated)"
        }
      },
      "meta_title": {
        "type": "Text",
        "config": {
          "label": "Meta Title"
        }
      },
      "meta_description": {
        "type": "Text",
        "config": {
          "label": "Meta Description"
        }
      },
      "slices": {
        "type": "Slices",
        "fieldset": "Slice Zone",
        "config": {
          "choices": {
            "text_block": {
              "type": "SharedSlice"
            },
            "image_section": {
              "type": "SharedSlice"
            },
            "quote_block": {
              "type": "SharedSlice"
            },
            "video_embed": {
              "type": "SharedSlice"
            },
            "image_gallery": {
              "type": "SharedSlice"
            }
          }
        }
      }
    }
  }
}
```

### 3.5 Slice: Hero Section

**File:** `slices/HeroSection/index.json`

```json
{
  "id": "hero_section",
  "type": "SharedSlice",
  "name": "HeroSection",
  "description": "Main hero banner with heading, description, and CTA buttons",
  "variations": [
    {
      "id": "default",
      "name": "Default",
      "docURL": "...",
      "version": "initial",
      "description": "Default",
      "imageUrl": "",
      "primary": {
        "heading": {
          "type": "Text",
          "config": {
            "label": "Heading",
            "placeholder": "Celebrating African Music Excellence"
          }
        },
        "subheading": {
          "type": "Text",
          "config": {
            "label": "Subheading",
            "placeholder": "Join us for the most prestigious night in African music"
          }
        },
        "description": {
          "type": "RichText",
          "config": {
            "label": "Description",
            "placeholder": "Hero description text"
          }
        },
        "background_image": {
          "type": "Image",
          "config": {
            "label": "Background Image",
            "constraint": {
              "width": 1920,
              "height": 1080
            }
          }
        },
        "background_video": {
          "type": "Link",
          "config": {
            "label": "Background Video URL",
            "placeholder": "Optional video background"
          }
        },
        "overlay_opacity": {
          "type": "Number",
          "config": {
            "label": "Overlay Opacity",
            "placeholder": "0-100",
            "min": 0,
            "max": 100
          }
        },
        "primary_cta_text": {
          "type": "Text",
          "config": {
            "label": "Primary CTA Text",
            "placeholder": "Vote Now"
          }
        },
        "primary_cta_link": {
          "type": "Link",
          "config": {
            "label": "Primary CTA Link",
            "allowTargetBlank": true
          }
        },
        "secondary_cta_text": {
          "type": "Text",
          "config": {
            "label": "Secondary CTA Text",
            "placeholder": "View Nominees"
          }
        },
        "secondary_cta_link": {
          "type": "Link",
          "config": {
            "label": "Secondary CTA Link",
            "allowTargetBlank": true
          }
        },
        "text_alignment": {
          "type": "Select",
          "config": {
            "label": "Text Alignment",
            "options": ["left", "center", "right"],
            "default_value": "center"
          }
        }
      },
      "items": []
    }
  ]
}
```

**Component:** `slices/HeroSection/index.tsx`

```tsx
import { Content } from '@prismicio/client';
import { PrismicRichText, SliceComponentProps } from '@prismicio/react';
import { PrismicNextImage, PrismicNextLink } from '@prismicio/next';
import { motion } from 'framer-motion';

export type HeroSectionProps = SliceComponentProps<Content.HeroSectionSlice>;

const HeroSection = ({ slice }: HeroSectionProps): JSX.Element => {
  const {
    heading,
    subheading,
    description,
    background_image,
    background_video,
    overlay_opacity,
    primary_cta_text,
    primary_cta_link,
    secondary_cta_text,
    secondary_cta_link,
    text_alignment,
  } = slice.primary;

  const alignmentClasses = {
    left: 'text-left items-start',
    center: 'text-center items-center',
    right: 'text-right items-end',
  };

  return (
    <section
      data-slice-type={slice.slice_type}
      data-slice-variation={slice.variation}
      className="relative min-h-screen flex items-center justify-center overflow-hidden"
    >
      {/* Background */}
      {background_video?.url ? (
        <video
          autoPlay
          loop
          muted
          playsInline
          className="absolute inset-0 w-full h-full object-cover"
        >
          <source src={background_video.url} type="video/mp4" />
        </video>
      ) : (
        background_image?.url && (
          <PrismicNextImage
            field={background_image}
            fill
            className="object-cover"
            priority
          />
        )
      )}

      {/* Overlay */}
      <div
        className="absolute inset-0 bg-black"
        style={{ opacity: (overlay_opacity || 50) / 100 }}
      />

      {/* Content */}
      <div className="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
        <motion.div
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8 }}
          className={`flex flex-col gap-6 ${
            alignmentClasses[text_alignment as keyof typeof alignmentClasses] ||
            alignmentClasses.center
          }`}
        >
          {/* Heading */}
          {heading && (
            <h1 className="font-raleway text-5xl md:text-7xl lg:text-8xl font-bold text-white leading-tight">
              {heading}
            </h1>
          )}

          {/* Subheading */}
          {subheading && (
            <h2 className="font-inter text-xl md:text-2xl lg:text-3xl text-white/90 max-w-3xl">
              {subheading}
            </h2>
          )}

          {/* Description */}
          {description && (
            <div className="prose prose-lg prose-invert max-w-3xl">
              <PrismicRichText field={description} />
            </div>
          )}

          {/* CTA Buttons */}
          <div className="flex flex-wrap gap-4 mt-4">
            {primary_cta_text && primary_cta_link && (
              <PrismicNextLink
                field={primary_cta_link}
                className="group relative px-8 py-4 bg-gradient-to-r from-[#6401CF] to-[#FF4350] text-white font-inter font-semibold rounded-full overflow-hidden transition-all duration-300 hover:scale-105"
              >
                <span className="relative z-10">{primary_cta_text}</span>
                <div className="absolute inset-0 bg-white opacity-0 group-hover:opacity-10 transition-opacity" />
              </PrismicNextLink>
            )}

            {secondary_cta_text && secondary_cta_link && (
              <PrismicNextLink
                field={secondary_cta_link}
                className="px-8 py-4 bg-white/10 backdrop-blur-sm text-white font-inter font-semibold rounded-full border-2 border-white/30 hover:bg-white/20 transition-all duration-300"
              >
                {secondary_cta_text}
              </PrismicNextLink>
            )}
          </div>
        </motion.div>
      </div>
    </section>
  );
};

export default HeroSection;
```

### 3.6 Slice: Text Block

**File:** `slices/TextBlock/index.json`

```json
{
  "id": "text_block",
  "type": "SharedSlice",
  "name": "TextBlock",
  "description": "Rich text content block",
  "variations": [
    {
      "id": "default",
      "name": "Default",
      "docURL": "...",
      "version": "initial",
      "description": "Default",
      "primary": {
        "heading": {
          "type": "Text",
          "config": {
            "label": "Heading"
          }
        },
        "content": {
          "type": "RichText",
          "config": {
            "label": "Content",
            "placeholder": "Rich text content..."
          }
        },
        "text_alignment": {
          "type": "Select",
          "config": {
            "label": "Text Alignment",
            "options": ["left", "center", "right"],
            "default_value": "left"
          }
        },
        "max_width": {
          "type": "Select",
          "config": {
            "label": "Max Width",
            "options": ["sm", "md", "lg", "xl", "full"],
            "default_value": "lg"
          }
        },
        "background_color": {
          "type": "Select",
          "config": {
            "label": "Background Color",
            "options": ["transparent", "light", "dark", "purple", "gradient"],
            "default_value": "transparent"
          }
        }
      },
      "items": []
    }
  ]
}
```

**Component:** `slices/TextBlock/index.tsx`

```tsx
import { Content } from '@prismicio/client';
import { PrismicRichText, SliceComponentProps } from '@prismicio/react';

export type TextBlockProps = SliceComponentProps<Content.TextBlockSlice>;

const TextBlock = ({ slice }: TextBlockProps): JSX.Element => {
  const { heading, content, text_alignment, max_width, background_color } =
    slice.primary;

  const alignmentClasses = {
    left: 'text-left',
    center: 'text-center mx-auto',
    right: 'text-right ml-auto',
  };

  const widthClasses = {
    sm: 'max-w-2xl',
    md: 'max-w-4xl',
    lg: 'max-w-6xl',
    xl: 'max-w-7xl',
    full: 'max-w-full',
  };

  const bgClasses = {
    transparent: 'bg-transparent',
    light: 'bg-white dark:bg-gray-100',
    dark: 'bg-black dark:bg-gray-900',
    purple: 'bg-[#6401CF]/10',
    gradient: 'bg-gradient-to-br from-[#6401CF]/10 to-[#FF4350]/10',
  };

  return (
    <section
      data-slice-type={slice.slice_type}
      data-slice-variation={slice.variation}
      className={`py-16 md:py-24 ${
        bgClasses[background_color as keyof typeof bgClasses] || ''
      }`}
    >
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div
          className={`${
            widthClasses[max_width as keyof typeof widthClasses] || ''
          } ${
            alignmentClasses[text_alignment as keyof typeof alignmentClasses] ||
            ''
          }`}
        >
          {heading && (
            <h2 className="font-raleway text-3xl md:text-4xl lg:text-5xl font-bold mb-8 dark:text-white">
              {heading}
            </h2>
          )}

          {content && (
            <div className="prose prose-lg dark:prose-invert max-w-none">
              <PrismicRichText field={content} />
            </div>
          )}
        </div>
      </div>
    </section>
  );
};

export default TextBlock;
```

### 3.7 Slice: CTA Banner

**File:** `slices/CTABanner/index.json`

```json
{
  "id": "cta_banner",
  "type": "SharedSlice",
  "name": "CTABanner",
  "description": "Call-to-action banner with fully editable buttons",
  "variations": [
    {
      "id": "default",
      "name": "Default",
      "docURL": "...",
      "version": "initial",
      "description": "Default",
      "primary": {
        "heading": {
          "type": "Text",
          "config": {
            "label": "Heading",
            "placeholder": "Ready to vote?"
          }
        },
        "description": {
          "type": "Text",
          "config": {
            "label": "Description",
            "placeholder": "Make your voice heard"
          }
        },
        "background_image": {
          "type": "Image",
          "config": {
            "label": "Background Image"
          }
        },
        "background_style": {
          "type": "Select",
          "config": {
            "label": "Background Style",
            "options": ["image", "gradient", "solid"],
            "default_value": "gradient"
          }
        }
      },
      "items": [
        {
          "button_text": {
            "type": "Text",
            "config": {
              "label": "Button Text",
              "placeholder": "Get Started"
            }
          },
          "button_link": {
            "type": "Link",
            "config": {
              "label": "Button Link",
              "allowTargetBlank": true
            }
          },
          "button_style": {
            "type": "Select",
            "config": {
              "label": "Button Style",
              "options": ["primary", "secondary", "outline"],
              "default_value": "primary"
            }
          }
        }
      ]
    }
  ]
}
```

**Component:** `slices/CTABanner/index.tsx`

```tsx
import { Content } from '@prismicio/client';
import { SliceComponentProps, PrismicRichText } from '@prismicio/react';
import { PrismicNextImage, PrismicNextLink } from '@prismicio/next';
import { motion } from 'framer-motion';

export type CTABannerProps = SliceComponentProps<Content.CtaBannerSlice>;

const CTABanner = ({ slice }: CTABannerProps): JSX.Element => {
  const { heading, description, background_image, background_style } =
    slice.primary;

  const buttonStyles = {
    primary:
      'bg-gradient-to-r from-[#6401CF] to-[#FF4350] text-white hover:scale-105',
    secondary: 'bg-white text-black hover:bg-gray-100',
    outline:
      'border-2 border-white text-white hover:bg-white hover:text-black',
  };

  return (
    <section
      data-slice-type={slice.slice_type}
      data-slice-variation={slice.variation}
      className="relative py-20 md:py-32 overflow-hidden"
    >
      {/* Background */}
      {background_style === 'image' && background_image?.url && (
        <>
          <PrismicNextImage
            field={background_image}
            fill
            className="object-cover"
          />
          <div className="absolute inset-0 bg-black/60" />
        </>
      )}

      {background_style === 'gradient' && (
        <div className="absolute inset-0 bg-gradient-to-br from-[#6401CF] to-[#FF4350]" />
      )}

      {background_style === 'solid' && (
        <div className="absolute inset-0 bg-black" />
      )}

      {/* Content */}
      <div className="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.6 }}
        >
          {heading && (
            <h2 className="font-raleway text-4xl md:text-5xl lg:text-6xl font-bold text-white mb-6">
              {heading}
            </h2>
          )}

          {description && (
            <p className="text-xl md:text-2xl text-white/90 mb-10">
              {description}
            </p>
          )}

          {/* CTA Buttons */}
          {slice.items.length > 0 && (
            <div className="flex flex-wrap justify-center gap-4">
              {slice.items.map((item, index) => (
                <PrismicNextLink
                  key={index}
                  field={item.button_link}
                  className={`px-8 py-4 font-inter font-semibold rounded-full transition-all duration-300 ${
                    buttonStyles[
                      item.button_style as keyof typeof buttonStyles
                    ] || buttonStyles.primary
                  }`}
                >
                  {item.button_text}
                </PrismicNextLink>
              ))}
            </div>
          )}
        </motion.div>
      </div>
    </section>
  );
};

export default CTABanner;
```

### 3.8 Slice: Feature Grid

**File:** `slices/FeatureGrid/index.json`

```json
{
  "id": "feature_grid",
  "type": "SharedSlice",
  "name": "FeatureGrid",
  "description": "Grid of features or benefits",
  "variations": [
    {
      "id": "default",
      "name": "Default",
      "docURL": "...",
      "version": "initial",
      "description": "Default",
      "primary": {
        "heading": {
          "type": "Text",
          "config": {
            "label": "Section Heading"
          }
        },
        "description": {
          "type": "Text",
          "config": {
            "label": "Section Description"
          }
        },
        "columns": {
          "type": "Select",
          "config": {
            "label": "Columns",
            "options": ["2", "3", "4"],
            "default_value": "3"
          }
        }
      },
      "items": [
        {
          "icon": {
            "type": "Image",
            "config": {
              "label": "Icon/Image"
            }
          },
          "title": {
            "type": "Text",
            "config": {
              "label": "Feature Title"
            }
          },
          "description": {
            "type": "RichText",
            "config": {
              "label": "Feature Description"
            }
          },
          "link_text": {
            "type": "Text",
            "config": {
              "label": "Link Text (optional)"
            }
          },
          "link_url": {
            "type": "Link",
            "config": {
              "label": "Link URL"
            }
          }
        }
      ]
    }
  ]
}
```

**Component:** `slices/FeatureGrid/index.tsx`

```tsx
import { Content } from '@prismicio/client';
import { PrismicRichText, SliceComponentProps } from '@prismicio/react';
import { PrismicNextImage, PrismicNextLink } from '@prismicio/next';
import { motion } from 'framer-motion';

export type FeatureGridProps = SliceComponentProps<Content.FeatureGridSlice>;

const FeatureGrid = ({ slice }: FeatureGridProps): JSX.Element => {
  const { heading, description, columns } = slice.primary;

  const columnClasses = {
    '2': 'md:grid-cols-2',
    '3': 'md:grid-cols-2 lg:grid-cols-3',
    '4': 'md:grid-cols-2 lg:grid-cols-4',
  };

  return (
    <section
      data-slice-type={slice.slice_type}
      data-slice-variation={slice.variation}
      className="py-16 md:py-24"
    >
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        {/* Section Header */}
        {(heading || description) && (
          <div className="text-center mb-16">
            {heading && (
              <h2 className="font-raleway text-3xl md:text-4xl lg:text-5xl font-bold mb-4 dark:text-white">
                {heading}
              </h2>
            )}
            {description && (
              <p className="text-lg md:text-xl text-gray-600 dark:text-gray-400 max-w-3xl mx-auto">
                {description}
              </p>
            )}
          </div>
        )}

        {/* Features Grid */}
        <div
          className={`grid grid-cols-1 ${
            columnClasses[columns as keyof typeof columnClasses] || ''
          } gap-8`}
        >
          {slice.items.map((item, index) => (
            <motion.div
              key={index}
              initial={{ opacity: 0, y: 20 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ duration: 0.5, delay: index * 0.1 }}
              className="group p-6 rounded-2xl border border-gray-200 dark:border-white/10 hover:border-[#6401CF] dark:hover:border-[#FF4350] transition-all duration-300 hover:shadow-xl"
            >
              {/* Icon */}
              {item.icon?.url && (
                <div className="mb-4 w-16 h-16 relative">
                  <PrismicNextImage
                    field={item.icon}
                    className="object-contain"
                  />
                </div>
              )}

              {/* Title */}
              {item.title && (
                <h3 className="font-raleway text-xl md:text-2xl font-bold mb-3 dark:text-white">
                  {item.title}
                </h3>
              )}

              {/* Description */}
              {item.description && (
                <div className="prose prose-sm dark:prose-invert mb-4">
                  <PrismicRichText field={item.description} />
                </div>
              )}

              {/* Link */}
              {item.link_text && item.link_url && (
                <PrismicNextLink
                  field={item.link_url}
                  className="inline-flex items-center text-[#6401CF] dark:text-[#FF4350] font-medium hover:underline"
                >
                  {item.link_text}
                  <svg
                    className="w-4 h-4 ml-1"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                  >
                    <path
                      strokeLinecap="round"
                      strokeLinejoin="round"
                      strokeWidth={2}
                      d="M9 5l7 7-7 7"
                    />
                  </svg>
                </PrismicNextLink>
              )}
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

export default FeatureGrid;
```

### 3.9 Slice: Image Gallery

**File:** `slices/ImageGallery/index.json`

```json
{
  "id": "image_gallery",
  "type": "SharedSlice",
  "name": "ImageGallery",
  "description": "Responsive image gallery",
  "variations": [
    {
      "id": "default",
      "name": "Default",
      "docURL": "...",
      "version": "initial",
      "description": "Default",
      "primary": {
        "heading": {
          "type": "Text",
          "config": {
            "label": "Gallery Heading"
          }
        },
        "layout": {
          "type": "Select",
          "config": {
            "label": "Layout",
            "options": ["grid", "masonry", "carousel"],
            "default_value": "grid"
          }
        }
      },
      "items": [
        {
          "image": {
            "type": "Image",
            "config": {
              "label": "Image"
            }
          },
          "caption": {
            "type": "Text",
            "config": {
              "label": "Caption"
            }
          }
        }
      ]
    }
  ]
}
```

### 3.10 Additional Slices for AMIA Platform

Create these additional slices following the same pattern:

1. **CountdownTimer** - Event countdown with editable date and labels
2. **NomineeShowcase** - Display nominees with filters
3. **WinnerCard** - Individual winner displays
4. **NewsGrid** - News articles grid
5. **VideoPlayer** - Embedded videos
6. **StatisticsBar** - Display stats (votes, nominees, etc.)
7. **PartnerLogos** - Partner/sponsor logos
8. **TestimonialSlider** - Testimonials carousel
9. **Timeline** - Event timeline
10. **Accordion** - FAQ/collapsible content
11. **CategoryGrid** - Award categories display
12. **SearchFilter** - Search and filter interface
13. **ArtistGrid** - Artist/icon database display
14. **QuoteBlock** - Pull quotes
15. **VideoEmbed** - YouTube/Vimeo embeds

---

## 4. Content Entry & Management

### 4.1 Creating Content in Prismic

**Step 1: Create Homepage**

1. Go to Prismic Dashboard → **Documents**
2. Click **Create new** → Select **Homepage**
3. Fill in main content:
   - **UID**: `homepage` (required for default locale)
   - **Title**: "African Music Icon Awards"
   - **Meta Title**: "AMIA 2026 - Celebrating African Music Excellence"
   - **Meta Description**: "Vote for your favorite artists..."
   - **Meta Image**: Upload OG image (1200x630px)

4. Add slices:
   - Click **Add a Slice** → Select **Hero Section**
   - Fill in all fields including CTA buttons
   - Add more slices (Countdown, Featured Nominees, etc.)

5. Click **Save**

**Step 2: Add Translations**

1. In the document, click **Add new language** (top right)
2. Select **French (France)**
3. Translate all content fields
4. Translate all slice content
5. **Important**: Keep the same UID structure
6. Save French version
7. Repeat for Spanish

**Step 3: Link Translations**

Prismic automatically links translations when you:
- Use the "Add new language" button
- Keep the same UID across locales

Verify linking:
```
en-us: /en/homepage
fr-fr: /fr/homepage
es-es: /es/homepage
```

### 4.2 Creating Other Pages

**Example: Awards About Page**

1. Create new → **Awards Page**
2. Fill in:
   - **UID**: `about`
   - **Page Type**: Select "about"
   - **Title**: "About the Awards"
   - **Subtitle**: "Celebrating African Musical Excellence Since..."
   - Add slices for content

3. Add translations (FR & ES)

4. Create other awards pages:
   - `categories` (Page Type: categories)
   - `judging-criteria` (Page Type: judging-criteria)
   - `ceremony` (Page Type: ceremony)
   - `programmes` (Page Type: programmes)

### 4.3 Content Organization Strategy

**Document Naming Convention:**
```
Homepage: homepage (unique per locale)
Awards Pages: awards-{slug}
Database Pages: database-{slug}
News Articles: news-{slug}-{date}
```

**Tags for Organization:**
```
- year:2026
- category:awards
- locale:en-us
- status:published
```

### 4.4 Managing Versions

**Content Workflow:**

1. **Draft**: Create content, not published
2. **Review**: Share preview link with team
3. **Publish**: Make live
4. **Update**: Edit published content
5. **Unpublish**: Remove from public

**Version Control:**
- Prismic automatically tracks changes
- View document history in sidebar
- Restore previous versions if needed

---

## 5. Fetching Content in Next.js

### 5.1 Root Layout with Locale

**File:** `app/layout.tsx`

```tsx
import { locales } from '@/lib/locales';
import './globals.css';

export async function generateStaticParams() {
  return locales.map((lang) => ({ lang }));
}

export default function RootLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: { lang: string };
}) {
  return (
    <html lang={params.lang || 'en'}>
      <body>{children}</body>
    </html>
  );
}
```

### 5.2 Fetching Homepage Content

**File:** `app/[lang]/page.tsx`

```tsx
import { Metadata } from 'next';
import { notFound } from 'next/navigation';
import { SliceZone } from '@prismicio/react';

import { createClient } from '@/prismicio';
import { components } from '@/slices';
import { locales, getPrismicLocale } from '@/lib/locales';

type Params = { lang: string };

export async function generateStaticParams() {
  return locales.map((lang) => ({ lang }));
}

export async function generateMetadata({
  params,
}: {
  params: Params;
}): Promise<Metadata> {
  const client = createClient();
  const page = await client
    .getSingle('homepage', {
      lang: getPrismicLocale(params.lang as any),
    })
    .catch(() => null);

  if (!page) {
    return {
      title: 'African Music Icon Awards',
    };
  }

  return {
    title: page.data.meta_title || page.data.title,
    description: page.data.meta_description,
    openGraph: {
      title: page.data.meta_title || page.data.title,
      description: page.data.meta_description,
      images: page.data.meta_image?.url
        ? [
            {
              url: page.data.meta_image.url,
              width: 1200,
              height: 630,
            },
          ]
        : [],
      locale: params.lang,
      alternateLocale: locales.filter((l) => l !== params.lang),
    },
  };
}

export default async function HomePage({ params }: { params: Params }) {
  const client = createClient();
  
  const page = await client
    .getSingle('homepage', {
      lang: getPrismicLocale(params.lang as any),
    })
    .catch(() => notFound());

  return (
    <>
      <SliceZone slices={page.data.slices} components={components} />
    </>
  );
}
```

### 5.3 Fetching Dynamic Pages

**File:** `app/[lang]/awards/[uid]/page.tsx`

```tsx
import { Metadata } from 'next';
import { notFound } from 'next/navigation';
import { SliceZone } from '@prismicio/react';

import { createClient } from '@/prismicio';
import { components } from '@/slices';
import { locales, getPrismicLocale } from '@/lib/locales';

type Params = { lang: string; uid: string };

export async function generateStaticParams() {
  const client = createClient();
  const pages = await client.getAllByType('awards_page');

  const params: Params[] = [];

  for (const page of pages) {
    for (const lang of locales) {
      params.push({
        lang,
        uid: page.uid,
      });
    }
  }

  return params;
}

export async function generateMetadata({
  params,
}: {
  params: Params;
}): Promise<Metadata> {
  const client = createClient();
  const page = await client
    .getByUID('awards_page', params.uid, {
      lang: getPrismicLocale(params.lang as any),
    })
    .catch(() => null);

  if (!page) {
    return {
      title: 'Page Not Found',
    };
  }

  return {
    title: page.data.meta_title || page.data.title,
    description: page.data.meta_description,
    openGraph: {
      title: page.data.meta_title || page.data.title,
      description: page.data.meta_description,
      images: page.data.meta_image?.url ? [page.data.meta_image.url] : [],
    },
  };
}

export default async function AwardsPage({ params }: { params: Params }) {
  const client = createClient();

  const page = await client
    .getByUID('awards_page', params.uid, {
      lang: getPrismicLocale(params.lang as any),
    })
    .catch(() => notFound());

  return (
    <>
      <div className="py-20">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h1 className="font-raleway text-4xl md:text-6xl font-bold mb-4">
            {page.data.title}
          </h1>
          {page.data.subtitle && (
            <p className="text-xl text-gray-600 dark:text-gray-400 mb-12">
              {page.data.subtitle}
            </p>
          )}
        </div>
      </div>

      <SliceZone slices={page.data.slices} components={components} />
    </>
  );
}
```

### 5.4 Fetching News Articles with Pagination

**File:** `app/[lang]/news/page.tsx`

```tsx
import { Metadata } from 'next';
import { notFound } from 'next/navigation';
import Link from 'next/link';
import { PrismicNextImage } from '@prismicio/next';

import { createClient } from '@/prismicio';
import { locales, getPrismicLocale } from '@/lib/locales';

type Params = { lang: string };

export async function generateMetadata({
  params,
}: {
  params: Params;
}): Promise<Metadata> {
  return {
    title: 'Latest News - African Music Icon Awards',
    description: 'Stay updated with the latest AMIA news and announcements',
  };
}

export default async function NewsPage({
  params,
  searchParams,
}: {
  params: Params;
  searchParams: { page?: string };
}) {
  const client = createClient();
  const page = parseInt(searchParams.page || '1');
  const pageSize = 12;

  const articles = await client
    .getByType('news_article', {
      lang: getPrismicLocale(params.lang as any),
      orderings: {
        field: 'my.news_article.publish_date',
        direction: 'desc',
      },
      page,
      pageSize,
    })
    .catch(() => notFound());

  return (
    <div className="py-20">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h1 className="font-raleway text-4xl md:text-6xl font-bold mb-12">
          Latest News
        </h1>

        {/* Articles Grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-12">
          {articles.results.map((article) => (
            <Link
              key={article.id}
              href={`/${params.lang}/news/${article.uid}`}
              className="group"
            >
              <article className="h-full border border-gray-200 dark:border-white/10 rounded-2xl overflow-hidden hover:border-[#6401CF] transition-all duration-300">
                {article.data.featured_image?.url && (
                  <div className="relative h-64 overflow-hidden">
                    <PrismicNextImage
                      field={article.data.featured_image}
                      fill
                      className="object-cover group-hover:scale-105 transition-transform duration-500"
                    />
                  </div>
                )}

                <div className="p-6">
                  {article.data.category && (
                    <span className="text-sm font-medium text-[#6401CF] dark:text-[#FF4350] mb-2 block">
                      {article.data.category}
                    </span>
                  )}

                  <h2 className="font-raleway text-xl font-bold mb-2 group-hover:text-[#6401CF] transition-colors">
                    {article.data.title}
                  </h2>

                  {article.data.excerpt && (
                    <p className="text-gray-600 dark:text-gray-400 mb-4">
                      {article.data.excerpt}
                    </p>
                  )}

                  <div className="flex items-center justify-between text-sm text-gray-500">
                    {article.data.author && (
                      <span>{article.data.author}</span>
                    )}
                    {article.data.publish_date && (
                      <time dateTime={article.data.publish_date}>
                        {new Date(article.data.publish_date).toLocaleDateString(
                          params.lang
                        )}
                      </time>
                    )}
                  </div>
                </div>
              </article>
            </Link>
          ))}
        </div>

        {/* Pagination */}
        {articles.total_pages > 1 && (
          <div className="flex justify-center gap-2">
            {Array.from({ length: articles.total_pages }, (_, i) => i + 1).map(
              (pageNum) => (
                <Link
                  key={pageNum}
                  href={`/${params.lang}/news?page=${pageNum}`}
                  className={`px-4 py-2 rounded-lg ${
                    pageNum === page
                      ? 'bg-gradient-to-r from-[#6401CF] to-[#FF4350] text-white'
                      : 'bg-gray-200 dark:bg-white/10 hover:bg-gray-300 dark:hover:bg-white/20'
                  }`}
                >
                  {pageNum}
                </Link>
              )
            )}
          </div>
        )}
      </div>
    </div>
  );
}
```

### 5.5 Client-Side Fetching with SWR (Optional)

For real-time updates or client-side filtering:

```tsx
'use client';

import useSWR from 'swr';
import { createClient } from '@/prismicio';

export function useNewsArticles(lang: string, category?: string) {
  const fetcher = async () => {
    const client = createClient();
    return client.getByType('news_article', {
      lang: getPrismicLocale(lang as any),
      filters: category
        ? [prismic.filter.at('my.news_article.category', category)]
        : [],
      orderings: {
        field: 'my.news_article.publish_date',
        direction: 'desc',
      },
    });
  };

  const { data, error, isLoading } = useSWR(
    `news-${lang}-${category || 'all'}`,
    fetcher,
    {
      revalidateOnFocus: false,
      dedupingInterval: 60000, // 1 minute
    }
  );

  return {
    articles: data?.results || [],
    isLoading,
    isError: error,
  };
}
```

---

## 6. Dynamic Pages

### 6.1 Complete Page Structure

**All AMIA Pages with Dynamic Routing:**

```typescript
// app/[lang]/page.tsx - Homepage
// app/[lang]/awards/[uid]/page.tsx - Awards pages
// app/[lang]/database/[uid]/page.tsx - Database pages
// app/[lang]/nominations/[uid]/page.tsx - Nominations pages
// app/[lang]/winners/[uid]/page.tsx - Winners pages
// app/[lang]/live/[uid]/page.tsx - Live pages
// app/[lang]/news/[uid]/page.tsx - News articles
// app/[lang]/rules/[uid]/page.tsx - Rules pages
// app/[lang]/jury/[uid]/page.tsx - Jury pages
// app/[lang]/contact/[uid]/page.tsx - Contact pages
```

### 6.2 Generating All Static Paths

**Create:** `lib/generateAllPaths.ts`

```typescript
import { createClient } from '@/prismicio';
import { locales } from './locales';

export async function generateAllPaths() {
  const client = createClient();
  
  const types = [
    'awards_page',
    'database_page',
    'nomination_page',
    'winner_page',
    'live_page',
    'news_article',
    'rules_page',
    'jury_page',
    'contact_page',
  ];

  const allPaths = [];

  for (const type of types) {
    const documents = await client.getAllByType(type);
    
    for (const doc of documents) {
      for (const lang of locales) {
        allPaths.push({
          lang,
          uid: doc.uid,
          type,
        });
      }
    }
  }

  return allPaths;
}
```

### 6.3 Revalidation Strategy

**For frequently updated content (news):**

```tsx
// app/[lang]/news/[uid]/page.tsx

export const revalidate = 3600; // Revalidate every hour

export default async function NewsArticlePage({ params }: { params: Params }) {
  // ... fetch and render
}
```

**For static content (awards pages):**

```tsx
// app/[lang]/awards/[uid]/page.tsx

export const revalidate = false; // Never revalidate (fully static)

export default async function AwardsPage({ params }: { params: Params }) {
  // ... fetch and render
}
```

### 6.4 On-Demand Revalidation

**Create webhook endpoint:**

**File:** `app/api/revalidate/route.ts`

```typescript
import { revalidatePath, revalidateTag } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const secret = request.nextUrl.searchParams.get('secret');
  const path = request.nextUrl.searchParams.get('path');
  const tag = request.nextUrl.searchParams.get('tag');

  // Verify secret
  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ message: 'Invalid secret' }, { status: 401 });
  }

  try {
    if (path) {
      revalidatePath(path);
      return NextResponse.json({ revalidated: true, path });
    }

    if (tag) {
      revalidateTag(tag);
      return NextResponse.json({ revalidated: true, tag });
    }

    return NextResponse.json(
      { message: 'Missing path or tag' },
      { status: 400 }
    );
  } catch (err) {
    return NextResponse.json(
      { message: 'Error revalidating' },
      { status: 500 }
    );
  }
}
```

**Configure in Prismic:**

1. Go to **Settings** → **Webhooks**
2. Add webhook:
   - **Name**: Next.js Revalidation
   - **URL**: `https://your-domain.com/api/revalidate?secret=YOUR_SECRET&path=/`
   - **Triggers**: Select "A document is published" and "A document is unpublished"

---

## 7. Slices Rendering

### 7.1 Slice Zone Setup

**File:** `slices/index.ts`

```typescript
import dynamic from 'next/dynamic';

// Import all slices
export const components = {
  hero_section: dynamic(() => import('./HeroSection')),
  text_block: dynamic(() => import('./TextBlock')),
  cta_banner: dynamic(() => import('./CTABanner')),
  feature_grid: dynamic(() => import('./FeatureGrid')),
  image_gallery: dynamic(() => import('./ImageGallery')),
  countdown_timer: dynamic(() => import('./CountdownTimer')),
  featured_nominees: dynamic(() => import('./FeaturedNominees')),
  categories_preview: dynamic(() => import('./CategoriesPreview')),
  hall_of_fame: dynamic(() => import('./HallOfFame')),
  video_highlights: dynamic(() => import('./VideoHighlights')),
  news_grid: dynamic(() => import('./NewsGrid')),
  statistics_bar: dynamic(() => import('./StatisticsBar')),
  partner_logos: dynamic(() => import('./PartnerLogos')),
  category_grid: dynamic(() => import('./CategoryGrid')),
  timeline: dynamic(() => import('./Timeline')),
  testimonial_slider: dynamic(() => import('./TestimonialSlider')),
  search_filter: dynamic(() => import('./SearchFilter')),
  artist_grid: dynamic(() => import('./ArtistGrid')),
  winner_showcase: dynamic(() => import('./WinnerShowcase')),
  country_selector: dynamic(() => import('./CountrySelector')),
  genre_filter: dynamic(() => import('./GenreFilter')),
  quote_block: dynamic(() => import('./QuoteBlock')),
  video_embed: dynamic(() => import('./VideoEmbed')),
  accordion: dynamic(() => import('./Accordion')),
  image_section: dynamic(() => import('./ImageSection')),
};
```

### 7.2 Using SliceZone in Pages

```tsx
import { SliceZone } from '@prismicio/react';
import { components } from '@/slices';

export default async function Page({ params }: { params: { lang: string } }) {
  const client = createClient();
  const page = await client.getSingle('homepage', {
    lang: getPrismicLocale(params.lang as any),
  });

  return (
    <main>
      <SliceZone slices={page.data.slices} components={components} />
    </main>
  );
}
```

### 7.3 Passing Context to Slices

For slices that need language or other context:

**File:** `slices/CountdownTimer/index.tsx`

```tsx
import { Content } from '@prismicio/client';
import { SliceComponentProps } from '@prismicio/react';
import { useParams } from 'next/navigation';

export type CountdownTimerProps =
  SliceComponentProps<Content.CountdownTimerSlice>;

const CountdownTimer = ({ slice }: CountdownTimerProps): JSX.Element => {
  const params = useParams();
  const lang = params.lang as string;

  // Use lang for translations
  const labels = {
    en: { days: 'Days', hours: 'Hours', minutes: 'Minutes', seconds: 'Seconds' },
    fr: { days: 'Jours', hours: 'Heures', minutes: 'Minutes', seconds: 'Secondes' },
    es: { days: 'Días', hours: 'Horas', minutes: 'Minutos', seconds: 'Segundos' },
  };

  // Rest of component...
};
```

### 7.4 Multilingual Slice Content

All slice text fields are automatically translated per locale. Example:

**English (en-us):**
```
Heading: "Vote for Your Favorites"
CTA Text: "Cast Your Vote"
```

**French (fr-fr):**
```
Heading: "Votez pour vos favoris"
CTA Text: "Votez maintenant"
```

**Spanish (es-es):**
```
Heading: "Vota por tus favoritos"
CTA Text: "Emitir tu voto"
```

---

## 8. Preview & Drafts

### 8.1 Preview API Route

**File:** `app/api/preview/route.ts`

```typescript
import { draftMode } from 'next/headers';
import { redirectToPreviewURL } from '@prismicio/next';
import { createClient } from '@/prismicio';

export async function GET(request: Request) {
  const client = createClient();

  draftMode().enable();

  return await redirectToPreviewURL({ client, request });
}
```

**File:** `app/api/exit-preview/route.ts`

```typescript
import { draftMode } from 'next/headers';
import { NextResponse } from 'next/server';

export async function GET() {
  draftMode().disable();
  
  return NextResponse.redirect(new URL('/', process.env.NEXT_PUBLIC_SITE_URL));
}
```

### 8.2 Configuring Preview in Prismic

**In Prismic Dashboard:**

1. Go to **Settings** → **Previews**
2. Add preview configuration:
   - **Site Name**: AMIA Production
   - **Domain**: `https://your-domain.com`
   - **Preview Route**: `/api/preview`

3. For development:
   - **Site Name**: AMIA Development
   - **Domain**: `http://localhost:3000`
   - **Preview Route**: `/api/preview`

### 8.3 Preview Toolbar

**File:** `app/[lang]/layout.tsx`

```tsx
import { PrismicPreview } from '@prismicio/next';
import { repositoryName } from '@/prismicio';

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <>
      {children}
      <PrismicPreview repositoryName={repositoryName} />
    </>
  );
}
```

### 8.4 Using Preview Mode

**Enable draft mode in fetching:**

```tsx
import { draftMode } from 'next/headers';
import { createClient } from '@/prismicio';

export default async function Page() {
  const { isEnabled } = draftMode();
  
  const client = createClient({
    previewData: isEnabled ? {} : undefined,
  });

  const page = await client.getSingle('homepage');

  return (
    <>
      {isEnabled && (
        <div className="fixed top-0 left-0 right-0 bg-yellow-500 text-black text-center py-2 z-50">
          Preview Mode Active
          <a href="/api/exit-preview" className="ml-4 underline">
            Exit Preview
          </a>
        </div>
      )}
      {/* Page content */}
    </>
  );
}
```

### 8.5 Multilingual Previews

Preview buttons automatically work with all locales. When content editors:

1. Edit English version → Click Preview → See English preview
2. Edit French version → Click Preview → See French preview
3. Edit Spanish version → Click Preview → See Spanish preview

The preview URL includes locale information automatically.

---

## 9. SEO & Metadata

### 9.1 Dynamic Metadata Generation

**File:** `app/[lang]/[...slug]/page.tsx`

```tsx
import { Metadata } from 'next';
import { createClient } from '@/prismicio';
import { locales, localeLabels, getPrismicLocale } from '@/lib/locales';

type Params = { lang: string; slug: string[] };

export async function generateMetadata({
  params,
}: {
  params: Params;
}): Promise<Metadata> {
  const client = createClient();
  
  // Fetch page data
  const page = await client
    .getByUID('page_type', params.slug.join('/'), {
      lang: getPrismicLocale(params.lang as any),
    })
    .catch(() => null);

  if (!page) {
    return {
      title: 'Page Not Found',
    };
  }

  // Generate alternate language URLs
  const alternateLanguages = locales
    .filter((locale) => locale !== params.lang)
    .reduce((acc, locale) => {
      acc[locale] = `/${locale}/${params.slug.join('/')}`;
      return acc;
    }, {} as Record<string, string>);

  return {
    title: page.data.meta_title || page.data.title || 'AMIA Awards',
    description: page.data.meta_description || '',
    keywords: page.data.keywords || '',
    authors: [{ name: 'African Music Icon Awards' }],
    creator: 'AMIA',
    publisher: 'African Music Icon Awards',
    
    // Open Graph
    openGraph: {
      title: page.data.meta_title || page.data.title,
      description: page.data.meta_description,
      url: `/${params.lang}/${params.slug.join('/')}`,
      siteName: 'African Music Icon Awards',
      images: page.data.meta_image?.url
        ? [
            {
              url: page.data.meta_image.url,
              width: 1200,
              height: 630,
              alt: page.data.meta_title || page.data.title,
            },
          ]
        : [],
      locale: params.lang,
      type: 'website',
    },

    // Twitter Card
    twitter: {
      card: 'summary_large_image',
      title: page.data.meta_title || page.data.title,
      description: page.data.meta_description,
      images: page.data.meta_image?.url ? [page.data.meta_image.url] : [],
      creator: '@AMIAwards',
    },

    // Alternates for multilingual
    alternates: {
      canonical: `/${params.lang}/${params.slug.join('/')}`,
      languages: alternateLanguages,
    },

    // Robots
    robots: {
      index: true,
      follow: true,
      googleBot: {
        index: true,
        follow: true,
        'max-video-preview': -1,
        'max-image-preview': 'large',
        'max-snippet': -1,
      },
    },
  };
}
```

### 9.2 Hreflang Tags

**File:** `app/[lang]/layout.tsx`

```tsx
import { locales, getPrismicLocale } from '@/lib/locales';

export default function LangLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: { lang: string };
}) {
  const currentPath =
    typeof window !== 'undefined' ? window.location.pathname : '';

  return (
    <>
      <head>
        {/* Hreflang tags for all locales */}
        {locales.map((locale) => (
          <link
            key={locale}
            rel="alternate"
            hrefLang={locale}
            href={`${process.env.NEXT_PUBLIC_SITE_URL}/${locale}${currentPath.replace(`/${params.lang}`, '')}`}
          />
        ))}
        
        {/* X-default for unknown languages */}
        <link
          rel="alternate"
          hrefLang="x-default"
          href={`${process.env.NEXT_PUBLIC_SITE_URL}/en${currentPath.replace(`/${params.lang}`, '')}`}
        />
      </head>
      {children}
    </>
  );
}
```

### 9.3 Structured Data (JSON-LD)

**File:** `lib/structuredData.ts`

```typescript
export function generateNewsArticleSchema(article: any, lang: string) {
  return {
    '@context': 'https://schema.org',
    '@type': 'NewsArticle',
    headline: article.data.title,
    description: article.data.excerpt,
    image: article.data.featured_image?.url,
    datePublished: article.data.publish_date,
    dateModified: article.last_publication_date,
    author: {
      '@type': 'Organization',
      name: 'African Music Icon Awards',
      url: `https://your-domain.com/${lang}`,
    },
    publisher: {
      '@type': 'Organization',
      name: 'African Music Icon Awards',
      logo: {
        '@type': 'ImageObject',
        url: 'https://your-domain.com/logo.png',
      },
    },
    mainEntityOfPage: {
      '@type': 'WebPage',
      '@id': `https://your-domain.com/${lang}/news/${article.uid}`,
    },
  };
}

export function generateEventSchema(event: any, lang: string) {
  return {
    '@context': 'https://schema.org',
    '@type': 'Event',
    name: 'African Music Icon Awards 2026',
    description: 'Annual celebration of African music excellence',
    startDate: event.data.event_date,
    endDate: event.data.event_end_date,
    eventStatus: 'https://schema.org/EventScheduled',
    eventAttendanceMode: 'https://schema.org/OfflineEventAttendanceMode',
    location: {
      '@type': 'Place',
      name: event.data.venue_name,
      address: {
        '@type': 'PostalAddress',
        addressCountry: event.data.country,
      },
    },
    image: event.data.event_image?.url,
    organizer: {
      '@type': 'Organization',
      name: 'African Music Icon Awards',
      url: `https://your-domain.com/${lang}`,
    },
  };
}
```

**Using in pages:**

```tsx
export default async function NewsArticlePage({ params }: { params: Params }) {
  const client = createClient();
  const article = await client.getByUID('news_article', params.uid, {
    lang: getPrismicLocale(params.lang as any),
  });

  const schema = generateNewsArticleSchema(article, params.lang);

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(schema) }}
      />
      {/* Article content */}
    </>
  );
}
```

### 9.4 Sitemap Generation

**File:** `app/sitemap.ts`

```typescript
import { MetadataRoute } from 'next';
import { createClient } from '@/prismicio';
import { locales } from '@/lib/locales';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const client = createClient();
  const sitemapEntries: MetadataRoute.Sitemap = [];

  const baseUrl = process.env.NEXT_PUBLIC_SITE_URL || 'https://your-domain.com';

  // Homepage
  for (const lang of locales) {
    sitemapEntries.push({
      url: `${baseUrl}/${lang}`,
      lastModified: new Date(),
      changeFrequency: 'daily',
      priority: 1,
    });
  }

  // All page types
  const types = [
    'awards_page',
    'database_page',
    'nomination_page',
    'winner_page',
    'live_page',
    'news_article',
    'rules_page',
    'jury_page',
    'contact_page',
  ];

  for (const type of types) {
    const documents = await client.getAllByType(type);

    for (const doc of documents) {
      for (const lang of locales) {
        sitemapEntries.push({
          url: `${baseUrl}/${lang}/${doc.uid}`,
          lastModified: new Date(doc.last_publication_date),
          changeFrequency: type === 'news_article' ? 'weekly' : 'monthly',
          priority: type === 'news_article' ? 0.8 : 0.6,
        });
      }
    }
  }

  return sitemapEntries;
}
```

### 9.5 Robots.txt

**File:** `app/robots.ts`

```typescript
import { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  const baseUrl = process.env.NEXT_PUBLIC_SITE_URL || 'https://your-domain.com';

  return {
    rules: [
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/api/', '/admin/'],
      },
    ],
    sitemap: `${baseUrl}/sitemap.xml`,
  };
}
```

---

## 10. Best Practices

### 10.1 Content Organization

**Folder Structure in Prismic:**

```
Documents
├── Homepage (1 per locale)
├── Awards
│   ├── About
│   ├── Categories
│   ├── Judging Criteria
│   ├── Ceremony
│   └── Programmes
├── Database
│   ├── Icons
│   ├── Winners & Nominees
│   ├── By Country
│   ├── By Genre
│   └── Search
├── Nominations
│   ├── Guidelines
│   ├── Eligibility
│   ├── Submit
│   ├── Dates
│   └── Process
├── Winners
│   ├── Current Year
│   ├── Nominees
│   ├── Speeches
│   └── Performances
├── Live
│   ├── Coverage
│   ├── Stream
│   └── Updates
├── News
│   ├── Articles (by date)
│   ├── Press Releases
│   ├── Videos
│   ├── Photos
│   └── Media Kits
├── Rules
│   ├── Awards Rules
│   ├── Policies
│   ├── Ethics
│   └── Voter Guidelines
├── Jury
│   ├── Information
│   ├── Biographies
│   ├── Voter Application
│   └── Voting Process
└── Contact
    ├── Contact Us
    ├── FAQ
    └── Support
```

### 10.2 Naming Conventions

**Documents:**
- Use lowercase with hyphens: `judging-criteria`
- Be descriptive: `awards-ceremony-2026` not `ceremony`
- Include year for time-sensitive content: `winners-2026`

**Custom Types:**
- Singular form: `news_article` not `news_articles`
- Use underscore: `awards_page` not `awardsPage`

**Slices:**
- PascalCase: `HeroSection` not `hero-section`
- Descriptive: `FeaturedNominees` not `Nominees`

**Fields:**
- Snake case: `meta_title` not `metaTitle`
- Clear purpose: `primary_cta_text` not `button1`

### 10.3 Performance Optimization

**Image Optimization:**

```tsx
import { PrismicNextImage } from '@prismicio/next';

// Responsive images
<PrismicNextImage
  field={slice.primary.image}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  priority={isAboveFold} // For LCP images
/>

// Fixed size images
<PrismicNextImage
  field={slice.primary.logo}
  width={200}
  height={100}
  quality={90}
/>
```

**Slice Loading:**

```tsx
// Dynamic imports with loading states
import dynamic from 'next/dynamic';

const HeavySlice = dynamic(() => import('./HeavySlice'), {
  loading: () => <div>Loading...</div>,
  ssr: true, // Server-side render
});
```

**Data Fetching:**

```tsx
// Parallel fetching
export default async function Page() {
  const [page, settings, menu] = await Promise.all([
    client.getSingle('homepage'),
    client.getSingle('settings'),
    client.getSingle('menu'),
  ]);

  return (/* ... */);
}
```

### 10.4 Type Safety

**Generate Types:**

```bash
npm run slicemachine
```

**Use Generated Types:**

```tsx
import { Content } from '@prismicio/client';

type HeroProps = SliceComponentProps<Content.HeroSectionSlice>;

const HeroSection = ({ slice }: HeroProps) => {
  // TypeScript knows all fields
  const heading = slice.primary.heading; // ✓ Type-safe
  const invalid = slice.primary.notExist; // ✗ TypeScript error
};
```

### 10.5 Content Validation

**Required Fields Checklist:**

- ✅ All CTA buttons have text AND links
- ✅ All images have alt text
- ✅ Meta titles are 50-60 characters
- ✅ Meta descriptions are 150-160 characters
- ✅ OG images are 1200x630px
- ✅ All dates are in correct format
- ✅ All links are tested and valid

**Create validation in Prismic:**

1. Mark critical fields as "Required"
2. Set character limits on text fields
3. Set image constraints (dimensions, file size)
4. Use Select fields for predefined options
5. Add helpful placeholder text

### 10.6 Translation Workflow

**Best Practices:**

1. **Complete English first** - Create and perfect English content before translating
2. **Use consistent terminology** - Create a translation glossary for brand terms
3. **Context matters** - Provide context for translators (e.g., "Vote Now" button vs "Vote Now" heading)
4. **Review all locales** - Test UI with longer translations (German, French often longer)
5. **Cultural adaptation** - Adapt idioms, not just direct translation

**Translation Checklist:**
- [ ] All text fields translated
- [ ] All button labels translated
- [ ] All image alt texts translated
- [ ] All meta tags translated
- [ ] Date formats localized
- [ ] Currency symbols adapted (if applicable)
- [ ] Phone numbers formatted correctly
- [ ] Address formats localized

### 10.7 Development Workflow

**Local Development:**

```bash
# Start Slice Machine for content modeling
npm run slicemachine

# Start Next.js dev server
npm run dev

# Generate types after changes
npm run slicemachine:generate
```

**Git Workflow:**

```bash
# .gitignore additions
.slicemachine/
prismicio-types.d.ts # Generated file
.env.local
```

**CI/CD Integration:**

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Generate Prismic types
        run: npm run slicemachine:generate
        env:
          PRISMIC_API_TOKEN: ${{ secrets.PRISMIC_API_TOKEN }}
          
      - name: Build
        run: npm run build
        env:
          PRISMIC_API_TOKEN: ${{ secrets.PRISMIC_API_TOKEN }}
          
      - name: Deploy to Vercel
        run: vercel --prod
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
```

### 10.8 Maintenance & Updates

**Regular Tasks:**

- **Weekly**: Review and publish news articles
- **Monthly**: Update nominee data
- **Quarterly**: Review and optimize images
- **Yearly**: Archive old content, update copyright

**Monitoring:**

```typescript
// Track Prismic API usage
// lib/analytics.ts

export async function logPrismicRequest(type: string) {
  if (process.env.NODE_ENV === 'production') {
    // Log to analytics service
    await analytics.track('prismic_request', { type });
  }
}
```

### 10.9 Error Handling

**Graceful Fallbacks:**

```tsx
export default async function Page({ params }: { params: Params }) {
  try {
    const client = createClient();
    const page = await client.getByUID('awards_page', params.uid);
    
    return <SliceZone slices={page.data.slices} components={components} />;
  } catch (error) {
    // Log error
    console.error('Failed to fetch page:', error);
    
    // Return fallback UI
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="text-center">
          <h1 className="text-4xl font-bold mb-4">Content Unavailable</h1>
          <p className="text-gray-600 mb-8">
            We're having trouble loading this page. Please try again later.
          </p>
          <Link
            href="/"
            className="px-6 py-3 bg-gradient-to-r from-[#6401CF] to-[#FF4350] text-white rounded-full"
          >
            Return Home
          </Link>
        </div>
      </div>
    );
  }
}
```

### 10.10 Security Checklist

- ✅ Store API tokens in environment variables
- ✅ Never commit `.env.local` to git
- ✅ Use preview secret for draft mode
- ✅ Validate webhook signatures
- ✅ Rate limit API endpoints
- ✅ Sanitize rich text output
- ✅ Use Content Security Policy headers
- ✅ Enable HTTPS in production

---

## Quick Start Checklist

### Phase 1: Setup (Day 1)
- [ ] Install Prismic packages
- [ ] Initialize Slice Machine
- [ ] Configure locales in Prismic
- [ ] Set up environment variables
- [ ] Create `prismicio.ts` configuration
- [ ] Set up folder structure

### Phase 2: Content Modeling (Days 2-3)
- [ ] Create Homepage custom type
- [ ] Create all page custom types (Awards, Database, etc.)
- [ ] Create News Article custom type
- [ ] Create all necessary slices
- [ ] Define slice variations
- [ ] Test slice rendering locally

### Phase 3: Content Entry (Days 4-5)
- [ ] Create Homepage content (EN)
- [ ] Add Homepage translations (FR, ES)
- [ ] Create all static pages
- [ ] Add page translations
- [ ] Upload all images
- [ ] Review and publish content

### Phase 4: Development (Days 6-8)
- [ ] Implement dynamic routes
- [ ] Set up metadata generation
- [ ] Configure preview mode
- [ ] Implement all slice components
- [ ] Test multilingual routing
- [ ] Add error handling

### Phase 5: SEO & Polish (Days 9-10)
- [ ] Generate sitemap
- [ ] Configure robots.txt
- [ ] Add structured data
- [ ] Implement hreflang tags
- [ ] Optimize images
- [ ] Test on all devices

### Phase 6: Launch (Day 11)
- [ ] Final content review
- [ ] Performance audit
- [ ] SEO audit
- [ ] Deploy to production
- [ ] Configure webhooks
- [ ] Monitor for issues

---

## Support Resources

### Documentation
- **Prismic Docs**: https://prismic.io/docs/nextjs
- **Next.js Docs**: https://nextjs.org/docs
- **Slice Machine**: https://prismic.io/docs/slice-machine

### Community
- **Prismic Forum**: https://community.prismic.io
- **Discord**: Join Prismic Discord server
- **GitHub**: Report issues on Prismic GitHub

### Tools
- **Prismic Dashboard**: https://prismic.io/dashboard
- **Slice Simulator**: Test slices in isolation
- **Preview Tools**: Test content before publishing

---

## Conclusion

This guide provides a complete framework for integrating Prismic CMS with your Next.js AMIA Awards platform. All content, including CTA buttons, headings, descriptions, and images, is fully editable through Prismic's intuitive interface, enabling content editors to manage the entire platform without touching code.

The multilingual setup ensures seamless content delivery in English, French, and Spanish, with proper SEO optimization and hreflang implementation for international audiences.

**Key Benefits:**
✅ **Fully Editable**: Every text element, button, image, and section  
✅ **Multilingual**: Complete EN/FR/ES support  
✅ **Type-Safe**: Full TypeScript integration  
✅ **SEO Optimized**: Automatic sitemap, metadata, structured data  
✅ **Preview Mode**: Test before publishing  
✅ **Performance**: Optimized images, static generation  
✅ **Scalable**: Easy to add new pages and content types  

Start building your world-class AMIA platform today! 🎵🌍
