# Next.js
## Tutorial
https://nextjs.org/learn/basics/create-nextjs-app

```
npm i next@latest react@latest react-dom@latest eslint-config-next@latest

npx create-next-app@latest nextjs-blog --use-npm --example "https://github.com/vercel/next-learn/tree/master/basics/learn-starter"
cd nextjs-blog

npm run dev
```

## Routing
- a page is a React Component exported from a file in the [pages directory](https://nextjs.org/docs/basic-features/pages).
- The component can have any name, but you must export it as a default export.