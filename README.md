# rslib-bundle-no-styles

A demonstration/reproduction that rslib will not import the generated `styles.css` style file in the bundled output.

## Description

In bundled mode, rslib will bundle all the js into `index.js`, and will bundle all the styles into `styles.css`. However, it will _not_ import `styles.css` into the `index.js` bundle, leading to the styles not being displayed when the bundled component is used.

## Reproduction steps

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Run build:

   ```bash
   npm run build
   ```

3. Inspect the `dist/index.js` file.

   Observe that there is no import of the `dist/index.css` file there. There _is_ the import in the `dist/Button.d.ts` however this is the typing file, not the js code file, so this will not work when used outside a typescript environment.
