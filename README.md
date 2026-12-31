# Vitest Browser Preact

Render a Preact component in a real browser, interact with it through Vitest
locators, and check what the user sees. Supports Preact 10 and 11 with Vitest
4 and 5 in Browser Mode.

## Getting started

If you already run Preact tests in Vitest Browser Mode, add the renderer and
skip to [the counter test](#test-a-counter).

```sh
pnpm add -D vitest-browser-preact
```

For a Preact app without Browser Mode, install Vitest and its Playwright
provider together. Keep the provider on the same version as Vitest.

```sh
pnpm add -D vitest @vitest/browser-playwright playwright @preact/preset-vite
pnpm exec playwright install chromium
```

In `vitest.config.ts`, enable headless Chromium. If you already have a Vite
config with the Preact plugin, add the `test` block there instead.

```ts
import { preact } from '@preact/preset-vite';
import { playwright } from '@vitest/browser-playwright';
import { defineConfig } from 'vitest/config';

export default defineConfig({
  plugins: [preact()],
  test: {
    browser: {
      enabled: true,
      headless: true,
      provider: playwright(),
      instances: [{ browser: 'chromium' }]
    }
  }
});
```

### Test a counter

Save this as `counter.test.tsx` and run `pnpm exec vitest run counter.test.tsx`.

```tsx
import { useState } from 'preact/hooks';
import { expect, test } from 'vitest';
import { render } from 'vitest-browser-preact';

function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}

test('increments on click', async () => {
  const screen = await render(<Counter />);
  const button = screen.getByRole('button');
  await button.click();
  await expect.element(button).toHaveTextContent('Count: 1');
});
```

### Use page.render

Importing the main entry point registers `page.render` and automatic cleanup.
For example, replace the test above with this one, keeping the same `Counter`:

```tsx
import 'vitest-browser-preact';
import { page } from 'vitest/browser';

test('increments on click', async () => {
  const screen = await page.render(<Counter />);
  await screen.getByRole('button').click();
  await expect.element(screen.getByText('Count: 1')).toBeVisible();
});
```

## Render Options

The `render` function accepts an options object as its second parameter with the following properties:

```ts
interface ComponentRenderOptions {
  // Optional HTMLElement where the component will be rendered
  container?: HTMLElement;
  // Optional HTMLElement that serves as the base element (defaults to document.body)
  baseElement?: HTMLElement;
  // Optional wrapper component that can wrap the rendered component
  wrapper?: ({ children }: { children: JSX.Element }) => JSX.Element;
}
```

Example with options:

```tsx
import { render } from 'vitest-browser-preact'

test('renders with custom container', async () => {
  const screen = await render(<MyComponent />, { 
    wrapper: ({ children }) => (
      <Context.Provider value={{ foo: 'bar' }}>
        {children}
      </Context.Provider>
    )
  });
});
```

## Rerendering and unmounting

`render()` returns a `Promise<RenderResult>`. The result's `rerender()` and
`unmount()` methods return `Promise<void>` and must also be awaited so their trace
markers finish before the next operation.

```tsx
const screen = await render(<MyComponent value="before" />);
await screen.rerender(<MyComponent value="after" />);
await screen.unmount();
```

## Cleanup

The main entry point runs `cleanup()` before each test. It unmounts the
components and removes the wrappers created by `render`, including those
inside a custom `baseElement`. If you supply a `container`, cleanup leaves
that element in place. Remove it yourself when the test is finished.

For manual control, import `render` and `cleanup` from
`vitest-browser-preact/pure`. This entry point skips both automatic cleanup
and the `page.render` extension.

## Contributing

Feel free to open issues and pull requests. All contributions are welcome!

## License

MIT 
