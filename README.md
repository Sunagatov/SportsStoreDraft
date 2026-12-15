<div align="center">
  <h1>Sports Store Draft</h1>
  <p><strong>🛒 Browse products by category, change cart quantities and try the Angular checkout form.</strong></p>
  <p>
    <a href="#local-development">🚀 Local setup</a> ·
    <a href="#available-commands">🧪 Commands</a> ·
    <a href="#find-your-way-around">🗂️ Source map</a> ·
    <a href="https://github.com/Sunagatov/SportsStoreDraft/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="package.json"><img alt="Angular 7" src="https://img.shields.io/badge/Angular_7-B42348?style=flat-square"></a>
    <a href="package.json"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2019 project.** The instructions use the original toolchain. Use an isolated local environment.

This exercise extends the [SportsStore starter](https://github.com/Sunagatov/SportsStore) with a catalogue, cart and checkout.

## 🧮 Check the cart total

The [sample catalogue](src/app/model/static.datasource.ts) prices Product 1 and Product 2 at 100 each. Add two units of Product 1 and one of Product 2. The cart should total **300**. Remove Product 2 and check that the total falls to **200**.

Compare the [cart calculations](src/app/model/cart.model.ts) with the [summary](src/app/store/cartSummary.component.ts) and [detail view](src/app/store/cartDetail.component.ts). Checkout logs the order to the console when using the static data source.

## What is included

- Product and category browsing with a static product data source.
- Cart summary and cart detail components.
- Checkout and order models.
- A separate JSON Server script with authentication middleware for backend experiments.

The default `StaticDataSource` returns in-memory products and logs orders to the
console. Checkout does not imply a persisted order or a payment integration.

## Stack

Angular 7.2 · TypeScript 3.2 · RxJS · Bootstrap · Angular CLI 7.3

## Local development

Use a Node/npm environment compatible with Angular CLI 7.3. The dependency
versions in [package.json](package.json) belong to that original toolchain.

```bash
npm install
npm start
```

Open `http://localhost:4200/`. To start the optional mock API in another terminal:

```bash
npm run json
```

The mock server listens on port `3500`. The current static data source does not
automatically switch to this API.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run build` | Compile the Angular application |
| `npm test` | Run Karma/Jasmine tests |
| `npm run lint` | Run the configured TSLint checks |
| `npm run e2e` | Run Protractor end-to-end tests |

## Find your way around

- [Store UI](src/app/store): catalogue, cart and checkout components.
- [Models](src/app/model): products, cart, orders and the static data source.
- [Mock data](data.js) and [middleware](authMiddleware.js): JSON Server support.
