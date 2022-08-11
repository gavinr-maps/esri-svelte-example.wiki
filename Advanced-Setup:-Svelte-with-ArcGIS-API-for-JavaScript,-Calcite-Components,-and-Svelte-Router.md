An example [Svelte](https://svelte.dev/) application that shows how use the [ArcGIS API for JavaScript](https://developers.arcgis.com/javascript/) to load a map, and also includes [Calcite Components](https://developers.arcgis.com/calcite-design-system/) and [Svelte SPA Router](https://github.com/ItalyPaleAle/svelte-spa-router). For a more basic setup, see the [repo README](https://github.com/gavinr/esri-svelte-example#esri-svelte-example).


## Prerequisites

1. Install [Node.js](https://nodejs.org/) (LTS version recommended)
2. If using VS Code, install [Svelte for VS Code extension](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode).

## Step by Step Directions

### Vite+Svelte Init

In the terminal, go to parent folder of where you want to start, then run:

```bash
npm init vite@latest
  (Name the folder the name of your repo, then choose "Svelte")
cd uiux-pathways-app
npm install
npm run dev
```

You now have a working Svelte app!

### Git Repo

This git stuff is optional.

1. In browser, [create new repo](https://github.com/new).
2. Then run in terminal:

```bash
git init
git add .
git commit -m "init"
git remote add origin git@github.com:gavinr/esri-svelte-example.git (REPLACE URL WITH YOUR REPO NAME!)
git push --set-upstream origin master
```

Your code is now stored in GitHub!

### Add Calcite

1. `npm install --save-dev @esri/calcite-components` 
2. Add to top of `App.svelte`:

  ```js
  import '@esri/calcite-components/dist/calcite/calcite.css';
  import { defineCustomElements, setAssetPath } from '@esri/calcite-components/dist/custom-elements';
  setAssetPath('https://unpkg.com/@esri/calcite-components@1.0.0-beta.67/dist/calcite/assets');
  defineCustomElements();
  ```

3. Update `counter.svelte` to be `<calcite-button...`
4. Replace paragraph text in `App.svelte`:

  ```svelte
  <calcite-icon icon="banana" />
  ```

You now have a Svelte app with Calcite Components!

### Add a Router

To have the illusion of multiple "website pages" we will use a router. Note that SvelteKit has this built in, but using SvelteKit is beyond the scope of this simplified demo.

1. `npm install --save-dev svelte-spa-router`
1. Stop the `npm run dev` task.
1. Rename `App.svelte` to `routes/HomePage.svelte`
   - Update imports in `HomePage.svelte` to be the correct relative paths.
1. Create a new file, `routes/MapPage.svelte`: `<div>MAP <calcite-icon icon="banana" /><a href="#/">Home</a></div>`
1. Create a new file, `App.svelte`:

  ```svelte
   <script>
    import Router from 'svelte-spa-router';
    import HomePage from './routes/HomePage.svelte';
    import MapPage from './routes/MapPage.svelte';

    const routes = {
      '/': HomePage,
      '/map': MapPage,
    }
  </script>

  <Router {routes}/>
  ```

1. Add a link to `HomePage.svelte`: `<a href="#/map">Map</a>`
1. Move the calcite block from `HomePage.svelte` to `App.svelte`
1. Move the `:root { ....` block in the `<style>` tag from `HomePage.svelte` to `App.svelte`.

You now have a Svelte app with multiple pages!

### Add a Map

Adding a map using the ArcGIS API for JavaScript to a second page.

1. `npm install @arcgis/core --save-dev`
1. Create a new file, `lib/Map.svelte`. Make [this](https://github.com/gavinr/esri-svelte-example/blob/master/src/App.svelte) the contents (but remove the `h1` and `p` from the file).
1. Add the map to `routes/MapPage.svelte`:

  ```html
  <script>
    import Map from '../lib/Map.svelte';
  </script>
  ```

  and:

  ```svelte
  <Map centerText="Loading ..." />
  ```

You now have a map in the page!

### Bonus: GitHub Actions Auto-publish

You can use github actions to automatically publish a public version of the application on GitHub Pages.

1. Create file: `.github/workflows/main.yml` with [these contents](https://github.com/gavinr/esri-svelte-example/blob/master/.github/workflows/main.yml).
2. Update `vite.config.js`:

  ```js
  export default defineConfig({
    plugins: [svelte()],
    // add: -----------------------------------------
    base: ""
  })
  ```
3. Add a blank file named `.nojekyll` in the `public` folder.
4. Commit and push.
5. See the `Actions` tab in your GitHub repository to see the build status.
6. Go to the `Settings > Pages` tab in your GitHub repository and enable GitHub Pages (Source: Branch: gh-pages).


### Issues?

If you see an issue with these instructions, please [open an issue](https://github.com/gavinr/esri-svelte-example/issues/new).

### Helpful Links

- [Vite Init](https://vitejs.dev/guide/#scaffolding-your-first-vite-project)
- [Svelte Tutorial](https://svelte.dev/tutorial/basics)
- [Esri Svelte Example](https://github.com/gavinr/esri-svelte-example#get-started)
- [Calcite](https://developers.arcgis.com/calcite-design-system/)
- [svelte-spa-router](https://github.com/ItalyPaleAle/svelte-spa-router)
- [GitHub Actions](https://docs.github.com/en/actions)