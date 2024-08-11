## How I Created Website?

```bash
npm create vite@latest
```

**Settings server port in `vite config` file:**

```js
export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
  }
})
```

```bash
npm install
```

