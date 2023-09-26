# Authoring a Theme

> WIP

## Create a NPM package

### Folder structure

```tree
package/
├── assets/
│   └── logo.png
├── components/
│   └── Button.astro
├── layouts/
│   └── Layout.astro
├── pages/
│   └── [...slug].astro
├── styles/
│   └── base.css
├── index.ts
└── package.json
```

### `package.json`

```json
{
  "name": "my-theme",
  "version": "0.0.1",
  "description": "",
  "license": "MIT",
  "scripts": {},
  "type": "module",
  "exports": {
    ".": "./index.ts",
    "./pages/*": "./pages/*",
    "./layouts/*": "./layouts/*",
    "./components/*": "./components/*",
    "./assets/*": "./assets/*",
    "./styles/*": "./styles/*"
  },
  "devDependencies": {
    "astro": "3.1.0"
  },
  "dependencies": {
    "astro-theme-provider": "0.0.1"
  }
}
```

### `index.ts`

```ts
// package/index.ts

import ThemeProvider from 'astro-theme-provider';

export default ThemeProvider({
  // ...
})
```

## Configure Theme Provider

```ts
// package/index.ts

import ThemeProvider from 'astro-theme-provider';
import { z } from 'astro/zod'

const configSchema = z.object({
  title: z.string(),
  description: z.string()
})

export type MyThemeConfig = z.infer<typeof configSchema>

export default ThemeProvider({
  name: 'my-theme',
  configSchema,
  entryPoints: {
    '[...slug]': 'my-theme/pages/[...slug].astro',
    '404': 'my-theme/pages/404.astro'
  },
  exports: {
    css: ['my-theme/styles/base.css'],
    components: {
      Layout: 'my-theme/layouts/Layout.astro',
      Button: 'my-theme/components/Button.astro'
    },
    assets: {
      logo: 'my-theme/assets/logo.png'
    }
  }
})
```