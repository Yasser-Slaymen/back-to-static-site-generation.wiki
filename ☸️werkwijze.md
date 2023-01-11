# How to start building your static website with Svelte and
Build statics pages (Static Site Generator)
In order to serve your pages with no server-side language (node or something else), you need to pre-render pages. In this way, you can use any platform for delivering static assets ([surge.sh](http://surge.sh/), Vercel, Netlify, GitHub Pages, Amazon S3 + Amazon CloudFront, etc.).To do that, SvelteKit needs an "adapter" to use during the building process.
### npm i -D @sveltejs/adapter-static@next

* ## npm i -D @sveltejs/adapter-static@next

In svelte.config.js you have to:

replace sveltejs/adapter-auto with the sveltejs/adapter-static;
configure the adapter with pages, assets, fallback
add prerender section.
So, your svelte.config.js file will be something like this one:

import preprocess from "svelte-preprocess";
//import adapter from "@sveltejs/adapter-auto";
import adapter from '@sveltejs/adapter-static';

/** @type {import('@sveltejs/kit').Config} */
```const config = {
  kit: {
    adapter: adapter({
      // default options are shown
      pages: 'build',
      assets: 'build',
      fallback: null
    }),
  },

  preprocess: [
    preprocess({
      postcss: true,
    }),
  ],
};

export default config;
```

Now you have to set some parameters in +layout.js file. If in your project the +layout.js file doesn't exist you have to create it as src/routes/+layout.js. The file has to define:

// if you want to generate a static html file
// for your page.
// Documentation: <[https://kit.svelte.dev/docs/page-options#prerender>](https://kit.svelte.dev/docs/page-options#prerender%3E)
export const prerender = true;

// if you want to Generate a SPA
// you have to set ssr to false.
// This is not the case (so set as true or comment the line)
// Documentation: <[https://kit.svelte.dev/docs/page-options#ssr>](https://kit.svelte.dev/docs/page-options#ssr%3E)
export const ssr = true;

// How to manage the trailing slashes in the URLs
// the URL for about page witll be /about with 'ignore' (default)
// the URL for about page witll be /about/ with 'always'
// <[https://kit.svelte.dev/docs/page-options#trailingslash>](https://kit.svelte.dev/docs/page-options#trailingslash%3E)
export const trailingSlash = 'ignore';

Now you can build your static files (in the build directory according with the configuration) with the command:

* ## npm run build

For testing locally your built files, you can use

npm run preview

Essentially, it serves locally your built files (not the svelte files, but the built files in your build directory).

To publish your files on the public server (Netlify, Vercel, [Surge.sh](http://surge.sh/), GitHub pages etc.) you need to copy the content of the build/ directory.

If you are using some service for publishing your website, that force you to use a subdirectory to serve your static files (for example GitHub pages), you can use paths in config.kit section:

paths: { base: '/your-repo-name', },