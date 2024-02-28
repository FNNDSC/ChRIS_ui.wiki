## Running Tests

Run all tests:

```shell
npm run test:e2e
```

Or, use a GUI to run tests one-by-one:

```shell
npm run test:ui
```

### Writing Tests

E2E tests can be recorded from user interactions. See https://playwright.dev/docs/codegen-intro

First, start the development server:

```shell
npm run dev:public
```

In another terminal, open the website and start recording tests:

```shell
npm run test:codegen
```

## Test User Accounts

For tests which require being logged in, use

```typescript
import { test, expect } from "./fixtures/loggedIn";
```

For tests which require being not logged in, use

```typescript
import { test, expect } from "./fixtures/notLoggedIn";
```

The fixtures in `./fixtures/loggedIn.ts` create new user accounts for each test worker.

## Persistent Data

Persistent data should be created by the `chrisui` user account as public feeds. Since tests depend on the state of the `chrisui` user, their password is kept secret. Contact [Jennings](https://matrix.to/#/@jennydaman:fedora.im) for their password.

## Helper Functions

- Use [Faker.js](https://fakerjs.dev/) to generate random fake data, e.g. names.
- Skip test depending on which browser or `isMobile`: see https://playwright.dev/docs/api/class-test#test-skip-3
- Use `helpers/expandSidebar.ts` to expand the page sidebar.
