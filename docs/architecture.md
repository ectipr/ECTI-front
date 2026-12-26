# Architecture

Deployment of the ECTI front end on Cloudflare Workers.

Render the diagrams again after editing the Mermaid source:

```bash
echo '{"args":["--no-sandbox"]}' > pp.json
npx -y @mermaid-js/mermaid-cli -p pp.json -i docs/architecture.md -o out/arch.md -e png -s 2
cp out/arch-1.png docs/img/deployment.png
```

Sections:

1. Deployment

Source of the Cloudflare parts: the migration notes for the Worker deployment. This repo holds no `wrangler` or OpenNext config, so those boxes are not traced to a file here. Everything else traces to code: `app/api/*`, `middleware.ts`, `lib/cache.ts`, and `ECTI-cms/src/index.ts`.

## 1. Deployment

The Worker serves pages and the four API routes. A page request tries the Cloudflare edge cache, then the HTML cache in R2, and only then renders with Next.js and reads Strapi. D1 holds the revalidation metadata that says whether an R2 entry is stale. Strapi is not connected to the deployed Worker yet, so the dashed links are the intended wiring.

![Deployment on Cloudflare Workers](img/deployment.png)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  user["Visitor browser"]
  editor["Editor in Strapi admin"]

  subgraph cf["Cloudflare"]
    edge["Edge cache"]
    subgraph worker["Worker: Next.js"]
      mw["middleware.ts<br/>locale redirect to /th"]
      pages["Pages [locale]/*<br/>server components, lib/*-data"]
      api["API routes<br/>/api/subscribe, /api/contact<br/>/api/application-status"]
      rev["/api/revalidate<br/>checks X-Webhook-Secret"]
    end
    r2[("R2<br/>rendered HTML cache")]
    d1[("D1<br/>revalidate metadata")]
  end

  subgraph cms["CMS, not connected yet"]
    strapi["Strapi 5<br/>REST API + webhook"]
    pg[("Postgres")]
  end

  brevo["Brevo<br/>email + double opt-in"]
  jotform["Jotform<br/>application status"]

  user -->|"1 request"| edge
  edge -->|"2 miss"| mw
  mw --> pages
  pages <-->|"3 read / write HTML"| r2
  pages -.->|"4 on R2 miss: fetch content"| strapi
  strapi --- pg

  edge -->|"form posts, not cached"| api
  api --> brevo
  api --> jotform

  editor -->|"publish / update"| strapi
  strapi -.->|"POST webhook"| rev
  rev -->|"record revalidate time"| d1
  pages -->|"is R2 entry stale?"| d1
```

</details>
