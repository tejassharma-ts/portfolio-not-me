# Client Portfolio

A portfolio website for a makeup and nail artist, built with **Gatsby**, **Tailwind CSS** and **Framer Motion**. Content and images are managed in **Contentful** (a headless CMS), so the client can update the gallery without touching code. Large images are lazy-loaded to keep the site fast on mobile.

![Portfolio home page: hero with the artist's name and a bridal makeup photo](.github/preview.jpg)

## Run locally

You need Node.js 18+ and a Contentful space with the site's content.

```bash
git clone https://github.com/tejassharma-ts/Client-Portfolio.git
cd Client-Portfolio
npm install
```

Create a `.env` file in the project root with your Contentful credentials:

```
SPACE_ID=your_contentful_space_id
ACCESS_TOKEN=your_contentful_delivery_token
```

Then start the dev server:

```bash
npm run develop
```

The site runs at http://localhost:8000. Use `npm run build` and `npm run serve` for a production build.
