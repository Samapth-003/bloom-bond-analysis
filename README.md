# Bloom Bond Analysis

Function 12 of Bloom, a set of separate tools for Indian markets. This one works entirely on its own.

Price, yield, duration and after-tax return of Indian government, state, treasury and company bonds.

## What it does

- Yield from price and price from yield on any settlement date, with interest earned so far
- The day-count rules Indian bonds use, checked against the Reserve Bank's worked examples
- Duration, convexity and full repricing when rates move
- After-tax yield for your slab, and the deposit rate that would match it
- Government yield curve and the extra yield of state and company bonds
- A calendar of every interest and maturity payment from the bonds you hold

## Use it

**On a phone, tablet or computer.** Serve this folder from any web host, GitHub Pages included, and open `index.html`. Your browser can install it to the home screen, and it keeps working offline. Files you load stay on your device.

**On your own computer.** With Node 22.13 or newer and nothing to install:

```sh
npm start        # opens a local server and prints its address
npm test
node cli.js src/sample.json
```

Opening `index.html` by double-clicking does not work, because browsers block script modules on `file://` pages. Use `npm start`.

**From code.**

```js
import { run } from "./src/index.js";
const { summary, records, notes } = run(input);
```

`input` is `{ bonds, settlement, economics, slabPct }`. A bond is `{ instrument, name, type: "gsec" | "sdl" | "tbill" | "corporate" | "taxfree", coupon, maturity, price | yieldPct, frequency, face, rating }`. `price` is clean, per ₹100. `face` is the rupee face value held. `economics` are function 09 records.

## Data

The page opens with sample data: invented companies, prices and events, always labelled. Load a list of bonds as CSV, or use the calculator with nothing loaded.

## Rules and rates

`src/rules.js` holds day-count rules, the RBI policy rates with their dates, and the long-term gains rate.

## Files

| Path | Holds |
|---|---|
| `src/index.js` | The calculations. No network, storage or clock |
| `src/rules.js` | Dated rates and contract terms, each with its source |
| `src/page.js` | The page |
| `src/lib.js`, `src/kit.js`, `src/kit.css` | File reading, statistics, forms and charts |
| `shared/` | Unmodified copies of the Bloom contract files |
| `server.js` | Optional server for the Bloom dashboard (`POST /v2/run`) |
| `test/` | Tests, including published worked examples where there are any |

For study and record keeping. Not investment or tax advice. It places no orders.
