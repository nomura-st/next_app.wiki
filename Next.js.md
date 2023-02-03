# Next.js
## Tutorial
https://nextjs.org/learn/basics/create-nextjs-app

```
npm i next@latest react@latest react-dom@latest eslint-config-next@latest
npx create-next-app@latest --typescript
npm run dev
```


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
- Files inside public can be referenced from the root of the application similar to [pages](https://nextjs.org/docs/basic-features/pages).

## Component
- Link
  - The [Link](https://nextjs.org/docs/api-reference/next/link) component enables client-side navigation(=page transition happens using JavaScript) between two pages in the same Next.js app.
  - Note: If you need to link to an external page outside the Next.js app, just use an <a> tag without Link.

- Image
  - The height and width props should be the desired rendering size, with an aspect ratio identical to the source image.

- If you want to customize the <html> tag, for example to add the lang attribute, you can do so by creating a pages/_document.js

### CSS
- CSS Module
  - [CSS Modules](https://nextjs.org/docs/basic-features/built-in-css-support#adding-component-level-css), the CSS file name must end with .module.css.

```
layout.module.css => .container {...}
layout.js => import styles from './layout.module.css';   ....  <div className={styles.container}>
```

- To load [global CSS](https://nextjs.org/docs/basic-features/built-in-css-support#adding-a-global-stylesheet) to your application, create a file called pages/_app.js with the following content:
  - you can add [global CSS](https://nextjs.org/docs/basic-features/built-in-css-support#adding-a-global-stylesheet) files by importing them from [pages/_app.js](https://nextjs.org/docs/advanced-features/custom-app). You cannot import global CSS anywhere else.

- Add Tailwind
```
https://nextjs.org/learn/basics/assets-metadata-css/styling-tips
```

### Pre Render
- [getStaticProps](https://nextjs.org/docs/basic-features/data-fetching#getstaticprops-static-generation) 
  - runs at build time in production, and…
Inside the function, you can fetch external data and send it as props to the page.
  - Note: In development mode, [getStaticProps](https://nextjs.org/docs/basic-features/data-fetching#getstaticprops-static-generation) runs on each request instead.

### Server Side Render(Render at Request Time)
- [getServerSideProps](https://nextjs.org/docs/basic-features/data-fetching#getserversideprops-server-side-rendering)
  - is called at request time, its parameter (context) contains request specific parameters.

### Client Side Rendering(Fetching in Browser)
- [useSWR](https://swr.vercel.app/)
  - React hook for data fetching called [SWR](https://swr.vercel.app/). We highly recommend it if you’re fetching data on the client side. It handles caching,

