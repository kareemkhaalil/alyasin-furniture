# Al-Yasin Furniture

Bilingual (Arabic-first, RTL) website for a furniture showroom: product catalogue, project gallery, offers and a contact page, with a small admin dashboard for editing content without touching code.

See [DEVELOPER_DOCUMENTATION.md](DEVELOPER_DOCUMENTATION.md) for the full tour of the codebase.

## Stack

Next.js 16 (App Router), TypeScript, Tailwind CSS, shadcn/ui, React Context. Content is kept in `localStorage` in this version, so there is no database to set up.

## Run it locally

Requires Node.js 20+.

```bash
git clone https://github.com/kareemkhaalil/alyasin-furniture.git
cd alyasin-furniture
npm install
npm run dev
```

Open http://localhost:3000. The admin dashboard is at `/admin`.

## Pages

| Route | What it shows |
| --- | --- |
| `/` | Homepage |
| `/products`, `/products/[id]` | Catalogue and product detail |
| `/projects`, `/projects/[id]` | Completed projects gallery |
| `/offers` | Current offers |
| `/contact` | Contact details and form |
| `/admin` | Content management (projects, products, offers, settings) |

## Note

Content lives in the browser's `localStorage` in this build. To run it as a real site with shared content, the data layer needs to move to a database or CMS first.
