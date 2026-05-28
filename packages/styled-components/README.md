<div align="center">
  <img alt="jackal" src="./docs/assets/jackal-cover.png" />
</div>

<br />

<div align="center">
  <strong>Fast, expressive styling for React.</strong>
  <br />
  Server components, client components, streaming SSR, React Native: one API.
  <br />
  <br />
  <a href="https://www.npmjs.com/package/jackal"><img src="https://img.shields.io/npm/dm/jackal.svg" alt="npm downloads"></a>
  <a href="https://bundlephobia.com/result?p=jackal" title="jackal latest minified+gzip size"><img src="https://badgen.net/bundlephobia/minzip/jackal" alt="gzip size"></a>
</div>

---

Style React components with real CSS, scoped automatically and delivered only when needed. No class name juggling, no separate files, no build step required.

- **Works everywhere React runs.** Server components, client components, streaming SSR, and React Native: same API, automatic runtime detection.
- **Full CSS, no compromises.** Media queries, pseudo-selectors, nesting, keyframes, global styles. If CSS supports it, so does jackal.
- **TypeScript-first.** Built-in types ship with the package. Props flow through to your styles with full inference: no `@types` install, no manual generics.
- **<13kB gzipped.** Small enough to disappear in your bundle. No build plugin required.

## Install

```sh
npm install jackal
```

<details>
<summary>pnpm / yarn</summary>

```sh
pnpm add jackal
```

```sh
yarn add jackal
```

</details>

## Quick examples

### Dynamic props

Vary styles based on component props. Prefix transient props with `$` to keep them off the DOM.

```tsx
import jackal from 'jackal';

const Button = jackal.button<{ $primary?: boolean }>`
  background: ${props => (props.$primary ? 'rebeccapurple' : 'white')};
  color: ${props => (props.$primary ? 'white' : 'rebeccapurple')};
  font-size: 1em;
  padding: 0.25em 1em;
  border: 2px solid rebeccapurple;
  border-radius: 3px;
`;

<Button>Normal</Button>
<Button $primary>Primary</Button>
```

### Extending styles

Build variants on top of existing jackal components.

```tsx
const TomatoButton = jackal(Button)`
  background: tomato;
  color: white;
  border-color: tomato;
`;
```

### Polymorphic `as` prop

Swap the rendered element without changing styles.

```tsx
// Renders an <a> tag with Button styles
<Button as="a" href="/home">
  Link Button
</Button>
```

### Pseudos and nesting

Use `&` to reference the component's generated class name; works with pseudo-classes, pseudo-elements, and nested selectors.

```tsx
const Input = jackal.input`
  border: 1px solid #ccc;
  border-radius: 4px;
  padding: 0.5em;

  &:focus {
    border-color: rebeccapurple;
    outline: none;
  }

  &::placeholder {
    color: #aaa;
  }
`;
```

### Animations

Define `@keyframes` once, reference them across components. Names are scoped automatically.

```tsx
import jackal, { keyframes } from 'jackal';

const rotate = keyframes`
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
`;

const Spinner = jackal.div`
  animation: ${rotate} 1s linear infinite;
  width: 40px;
  height: 40px;
  border: 3px solid rebeccapurple;
  border-top-color: transparent;
  border-radius: 50%;
`;
```

### Theming

Share design tokens across your app via React context. Every jackal component receives `props.theme`.

```tsx
import jackal, { ThemeProvider } from 'jackal';

const theme = {
  fg: 'rebeccapurple',
  bg: 'white',
};

const Card = jackal.div`
  background: ${props => props.theme.bg};
  color: ${props => props.theme.fg};
  padding: 2em;
`;

<ThemeProvider theme={theme}>
  <Card>Themed content</Card>
</ThemeProvider>;
```

### RSC-compatible themes

`createTheme` turns your tokens into CSS custom properties. Class name hashes stay stable across theme variants, so there's no hydration mismatch when switching light/dark.

```tsx
import jackal, { createTheme, ThemeProvider } from 'jackal';

const { theme, GlobalStyle: ThemeVars } = createTheme({
  colors: {
    fg: 'rebeccapurple',
    bg: 'white',
  },
  space: {
    md: '1rem',
  },
});

const Card = jackal.div`
  color: ${theme.colors.fg}; /* var(--jk-colors-fg, rebeccapurple) */
  background: ${theme.colors.bg};
  padding: ${theme.space.md};
`;

// Render <ThemeVars /> at the root to emit the CSS variable declarations
// Pass the theme to ThemeProvider for stable hashes
<ThemeProvider theme={theme}>
  <ThemeVars />
  <Card>Token-driven content</Card>
</ThemeProvider>;
```

Tokens are placeholder references that resolve at render time, not raw values. Interpolate them anywhere a CSS value goes; don't combine them with JS arithmetic. For runtime composition use `calc()`, or reach for `theme.raw.space.md` when you genuinely need the original number in JS.

```tsx
// works
padding: ${theme.space.md};
margin: ${theme.space.sm} ${theme.space.md};
top: calc(${insets.top}px + ${theme.space.md});

// breaks: JS `+` produces a malformed string the browser drops
top: ${insets.top + theme.space.md};
```

### Shared styles with `css`

Extract reusable style blocks to share across components or apply conditionally.

```tsx
import jackal, { css } from 'jackal';

const truncate = css`
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
`;

const Label = jackal.span`
  ${truncate}
  max-width: 200px;
`;
```

### Styling third-party components

Wrap any component that accepts a `className` prop.

```tsx
import jackal from 'jackal';
import { Link } from 'react-router-dom';

const StyledLink = jackal(Link)`
  color: rebeccapurple;
  text-decoration: none;

  &:hover {
    text-decoration: underline;
  }
`;
```

### Global styles

Inject app-wide CSS like resets and font faces. Supports theming and dynamic updates.

```tsx
import { createGlobalStyle } from 'jackal';

const GlobalStyle = createGlobalStyle`
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
  }
`;

// Render <GlobalStyle /> at the root of your app
```

### Attrs

Set default or static HTML attributes so consumers don't have to.

```tsx
const PasswordInput = jackal.input.attrs({
  type: 'password',
  placeholder: 'Enter password',
})`
  border: 1px solid #ccc;
  padding: 0.5em;
`;
```

The function form receives a second `ast` argument for bridging declarations or theme tokens into props on third-party components. `peek` reads a value; `pop` reads and removes it from the rendered style. Both accept either a CSS property name or a typed dot-separated theme path:

```tsx
import { Path } from 'react-native-svg';

const Icon = jackal(Path).attrs((_props, ast) => ({
  fill: ast.pop('color'), // lift the CSS color decl
  stroke: ast.peek('palette.brand'), // read from theme via typed path
}))`
  color: red;
`;
```

Both methods take an optional fallback as the second argument, returned when the value is missing. The lift happens at construction time when the callback's behavior is fully determined by static declarations, so renders pay nothing extra.

## Community

[Contributing guidelines](./CONTRIBUTING.md) | [Code of Conduct](./CODE_OF_CONDUCT.md)

## License

Licensed under the MIT License. See [LICENSE](./LICENSE) for details.
