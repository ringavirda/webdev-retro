# Web-development retrospective

This bunch of examples was created to show how the method for building web-sites progressed. There are seven examples, from the most basic site to somewhat full web-app, so you can trace the changes with added technologies and introduced practices. Hope this helps with understanding of how modern web-apps are built and structured (on the basic level).

Everything is configured as a pnpm workspace with one package per stage in `apps/`, so you can build and run everything using workspace commands. The package names are `@webdev-retro/basic`, `transpiler`, `bundler`, `typescript`, `react`, `vite`, `client` and `server`. Here is the table of all the commands, that most of the workspaces implement:

|  Command   | Usage                                             | Description                                                                                                                                                                                                                                                      |
| :--------: | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **clean**  | `pnpm --filter @webdev-retro/<name> clean`  | Removes all build artefacts and recreates the `dist` folder for the workspace.                                                                                                                                                                                   |
|  **lint**  | `pnpm --filter @webdev-retro/<name> lint`    | Performs linting for main source files using `eslint` and fixes any issues if such are found. <br />Usually called together with the `build` command.                                                                                                            |
| **format** | `pnpm --filter @webdev-retro/<name> format` | Uses `prettier` to reformat the code base of the project to the typical code standards. <br />Don't confuse with `.editorconfig` which is read only by the code editor. Usually called together with the `build` command.                                      |
| **build**  | `pnpm build` <br />`pnpm --filter @webdev-retro/<name> build`        | Compiles/transforms/moves all necessary files to the `dist` directory using project's configured building tools.<br />Usually calls `webpack` under the hood and depends on `clean`,  `lint` and `format` commands.                                             |
| **serve**  | `pnpm --filter @webdev-retro/<name> serve`   | Starts up a test server for the given workspace.<br />Can be plain `http-server`, `webpack-dev-server` or `express` server.<br />Usually you will get a url in the output on the `localhost` that you can follow to see the rendered application in the browser. |

## Structure of the project

- package.json - contains `build` and `clean-all` scripts that manage all packages in workspace.
- pnpm-workspace.yaml - lists `apps/*` as the workspace packages.
- **apps/** - one folder per stage. Every tool config sits in the root of its stage under the name the tool looks for by default.
- **apps/0-basic/** (`@webdev-retro/basic`) - the most simplistic web-site example that consists only of `index.html`, `index.js` and `styles.css` files. Uses DOM to manipulate the HTML markup structure and display downloaded image. That's it.
  - src/ - all the source files for the project.
  - package.json - contains definition for scripts `clean`, `build` and `serve`. Build here simply copies all the files from `src` to `dist`.
- **apps/1-transpiler/** (`@webdev-retro/transpiler`) - adds support for the old browsers through the use of transpiler, babel in this case. You can read more about it here: [Babel Docs](https://babeljs.io/docs/ "Link to babeljs.io")
  - src/ - all the source files for the project, `index.js` here is split into two files.
  - package.json - contains definition for scripts `clean`, `build` and `serve`. Build calls `babel` to transpile all `js` files and copy others from `src` to `dist`.
  - babel.config.json - specifies `preset-env` for babel.
  - .browserslistrc - the browsers that babel transpiles for.
- **apps/2-bundler/** (`@webdev-retro/bundler`) - support multi-file/type projects by combining everything into one `js` file. Here we use `webpack` with some loaders and plugins to compile everything into `index.html`, `main.bundle.js`, `main.bundle.css`. View more information here: [Webpack Docs](https://webpack.js.org/concepts/ "Link to webpack.org")
  - src/ - all the source files for the project, `.js` files only.
    - styles/ - `.css` files with styling for html elements.
    - index.html - template for the rendered html file.
    - style.css - import file for other `.css` files.
  - package.json - contains definition for scripts `clean`, `build` and `serve`. Build calls `webpack` to compile everything to `dist`.
  - babel.config.json - specifies `preset-env` for babel.
  - webpack.config.cjs - configures entry point for the bundle, loaders for `.js` and `.css` files, as well as `HTMLWebpackPlugin` for templated `index.html` and `MiniCSSExtractPlugin` for separate `main.bundle.css`.
- **apps/3-typescript/** (`@webdev-retro/typescript`) - modify the build to support Typescript instead of Javascript. Actually OOP and static typing is always welcome, so if you need to recall what Typescript is, look here: [Typescript Docs](https://www.typescriptlang.org/docs/ "Link to typescriptlang.org"). We also add support for linting and formatting in this version with [Eslint](https://eslint.org/docs/latest/ "Docs") and [Prettier](https://prettier.io/docs/ "Docs").
  - .prettierrc - config for prettier, basically nothing there.
  - babel.config.json - the same as earlier.
  - eslint.config.mjs - typical Typescript Eslint configuration.
  - tsconfig.json - generic configs for Typescript compiler that targets `ESNext`.
  - webpack.config.cjs - we added `ts-loader` and support for the `.ts` files here.
  - src/ - all the source files for the project.
    - styles/ - `.css` moved here for simplicity of linting.
    - index.html - template for the rendered html file.
  - package.json - defines `clean`, `lint`, `format`, `build` and `serve`. Build calls `webpack` to compile everything to `dist` and Serve starts webpack's own dev-server.
- **apps/4-react/** (`@webdev-retro/react`) - finally stop using DOM directly and introduce React library to render UI in the SPA style. To do that we need to add support for JSX into Typescript and Babel. For more information about React you can read the docs as always: [React Docs](https://react.dev/learn "Link to react.dev")
  - .prettierrc, eslint.config.mjs - the same as previous.
  - babel.config.json - added `preset-react` to support transpilation of JSX.
  - tsconfig.json - added support for JSX.
  - webpack.config.cjs - updated resolving for `.tsx` files.
  - src/ - all the source files for the project, the entry point is `main.tsx`.
    - styles/ - `.css` files here.
    - index.html - template for the rendered html file.
  - package.json - defines `clean`, `lint`, `format`, `build` and `serve`.
- **apps/5-vite/** (`@webdev-retro/vite`) - the same React Doro on [Vite](https://vite.dev/ "Link to vite.dev"), which replaces Babel, webpack and their loaders. One `vite.config.ts` with the React plugin does what the webpack and babel configs did before; the page loads `src/main.tsx` straight from `index.html` as a native module.
  - index.html - the page itself, with `<script type="module">` pointing at `src/main.tsx`. Vite expects it in the root of the package.
  - vite.config.ts - only the React plugin.
  - tsconfig.json - the same as before, with `jsx` set to `react-jsx` and no emit, since Vite transpiles.
  - eslint.config.js - the same rules as before.
  - src/ - all the source files, the entry point is `main.tsx`.
  - package.json - defines `dev`, `build`, `preview`, `lint` and `format`. Build type-checks with `tsc` and then runs `vite build --base=./`, so `dist/index.html` loads its assets by relative paths and opens from any folder (Live Server included).
- **apps/7-client/** (`@webdev-retro/client`) and **apps/7-server/** (`@webdev-retro/server`) - to make this web-site into a self-sustaining app we need to add backend part and for that we'll need [Express](https://expressjs.com/en/starter/installing.html "Link to expressjs.com"). For this example there are two apps `client` and `server` configured as separate packages but run from the workspace. For more info about the client-server architecture in general check out this article: [MDN Client-Server](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview "Link to developer.mozilla.org")
  - 7-client/ - front-end React application that was generated with Vite. Structure mostly the same as previous, just simplified.
    - src/ - all of the source files.
    - package.json - defines default Vite build scripts. Build renders the app into `dist`.
    - vite.config.ts - the Vite config: relative asset paths, and in `pnpm dev` a proxy that sends `/api` to the server on port 5000.
    - The client calls the relative `/api/doro`, so it works only next to its server: open http://localhost:5000 after `pnpm --filter @webdev-retro/server serve`, or run the server and `pnpm --filter @webdev-retro/client dev` together.
  - 7-server/ - back-end Express application that serves the built front-end to the user as static files and has endpoints for the status message and the image.
    - assets/ - static files that get loaded using back-end go here.
    - src/ - all of the source files as `.ts`, with `.js` extensions in the relative imports as Node's ESM requires.
    - eslint.config.mjs, .prettierrc, tsconfig.json - the same as before, with `tsconfig.json` set to `NodeNext` modules and `dist` as the output.
    - package.json - defines `clean`, `lint`, `format`, `build` and `serve` targets, where `build` runs `tsc` to compile the server files into `dist` and `serve` runs them on Node. The server serves `apps/7-client/dist`, so the client has to be built first: `pnpm --filter @webdev-retro/client build`. The server lists the client as a workspace dependency, so `pnpm -r build` does it in the right order.
