# Virtual Scroll List

A virtual scroll list in React and TypeScript, written from scratch without react-window or any other virtualization library.

I wanted to understand what those libraries actually do, so I built the core idea myself. Long lists get slow because the browser has to render every row, even the ones you can't see. This list only renders the rows in view, plus a few extra above and below.

## How it works

- The list reads `scrollTop` from the scroll container on every scroll.
- From that it works out the first and last visible row (`startIndex`, `endIndex`), with a buffer of 3 rows on each side so fast scrolling doesn't show gaps.
- Only those rows are rendered. Two empty spacer divs, one above and one below, keep the full scroll height, so the scrollbar behaves as if all rows are there.

The demo has 1,000 rows, but the DOM only ever holds about 16 of them.

## Run it

```bash
npm install
npm start
```

Open http://localhost:3000 and scroll. The numbers under the list show the scroll position and which rows are rendered right now.

## Limitations

- Row height and container height are fixed (40px and 400px). Rows with different heights would need measuring.
- No tests yet.

## What I want to add next

- Height and buffer passed in as props
- Support for rows with different heights
- A few tests for the index calculations

## License

MIT
