## Create a NPM package

### Folder structure

```tree
package/
├── assets/
│   └── logo.png
│   └── ...
├── components/
│   └── Button.astro
│   └── ...
├── layouts/
│   └── Layout.astro
│   └── ...
├── pages/
│   └── index.astro
│   └── [...slug].astro
│   └── ...
├── styles/
│   └── base.css
│   └── ...
├── index.ts
└── package.json
```

### `package.json`

```json
// package/package.json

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
import { z } from 'astro/zod'

const configSchema = z.object({
  title: z.string(),
  description: z.string(),
  // ...
})

export type MyThemeConfig = z.infer<typeof configSchema>

export default ThemeProvider({
  name: 'my-theme',
  configSchema,
  entryPoints: {
    '/': 'my-theme/pages/index.astro',
    '[...slug]': 'my-theme/pages/[...slug].astro',
     // ...
  },
  exports: {
    css: ['my-theme/styles/base.css'],
    components: {
      Layout: 'my-theme/layouts/Layout.astro',
      Button: 'my-theme/components/Button.astro',
      // ...
    },
    assets: {
      logo: 'my-theme/assets/logo.png',
      // ...
    }
  }
})
```

### `virtual.d.ts`

```ts
// package/virtual.d.ts

declare module 'virtual:my-theme/context' {
  const Config: import('astro').AstroConfig;
  export default Config;
}

declare module 'virtual:my-theme/config' {
  const Config: import('my-theme').MyThemeConfig;
  export default Config;
}

declare module 'virtual:my-theme/css' {}

declare module 'virtual:my-theme/components' {
  export const Layout: typeof import('./layouts/Layout.astro').default;
  export const Button: typeof import('./components/Button.astro').default;
  // ...
}

declare module 'virtual:my-theme/assets' {
  type ImageMetadata = import('astro').ImageMetadata;
  export const logo: ImageMetadata
  // ...
}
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
      Button: 'my-theme/components/Button.astro',
      // ...
    },
    assets: {
      logo: 'my-theme/assets/logo.png'
      // ...
    }
  }
})
```

### Example

[Example of a theme package](https://github.com/BryceRussell/astro-theme-provider/tree/master/examples/test/package)