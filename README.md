# Node Packages, Tools and Checklists

## Attribution

- Based on [Yoni Goldberg](https://github.com/goldbergyoni)'s [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices) repository
- Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- All credits go to
  - [Yoni Goldberg](https://github.com/goldbergyoni) and the [Steering Committee](https://github.com/goldbergyoni/nodebestpractices#steering-committee)
  - [Contributors](https://github.com/goldbergyoni/nodebestpractices#contributors-)
  - [Steering Committee Emeriti](https://github.com/goldbergyoni/nodebestpractices#steering-committee-emeriti)

## Introduction

Contains links to package, tool recommendations from the description of each best practice where available.

The titles of the best practices are available as checklists under their category linking back to the original repository.

[Going To Production Practices](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#5-going-to-production-practices) and [Docker Best Practices](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#8-docker-best-practices) are left out intentionally and will be added at a later date.

# Package Recommendations

- 1.4 [Convict](https://github.com/mozilla/node-convict), [env-var](https://github.com/evanshortiss/env-var) or [Zod](https://zod.dev/)
- 1.5 [NestJS](https://nestjs.com/), [Express](https://expressjs.com/), [Koa](https://koajs.com/) or [Fastify](https://fastify.dev/)
- 2.7 [Pino](https://getpino.io/#/) or [Winston](https://github.com/winstonjs/winston)
- 2.11 [Ajv](https://ajv.js.org/), [Zod](https://zod.dev/) or [TypeBox](https://sinclairzx81.github.io/typebox/)
- 3.1 [ESLint](https://eslint.org/) and [Prettier](https://prettier.io/)
- 3.2 [eslint-plugin-node](https://github.com/mysticatea/eslint-plugin-node), [eslint-plugin-mocha](https://github.com/lo1tuma/eslint-plugin-mocha) and [eslint-plugin-jest](https://github.com/jest-community/eslint-plugin-jest)
- 4.4 [nvm](https://github.com/nvm-sh/nvm) or [Volta](https://volta.sh/)
- 4.7 [Istanbul](https://istanbul.js.org/)
- 4.10 [Nock](https://github.com/nock/nock) or [MockServer](https://www.mock-server.com/)
- 6.1 [eslint-plugin-security](https://github.com/eslint-community/eslint-plugin-security)
- 6.2 [node-rate-limiter-flexible](https://github.com/animir/node-rate-limiter-flexible) or [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit)
- 6.4 [Sequelize](https://sequelize.org/), [Knex.js](https://knexjs.org/) or [Mongoose ODM](https://mongoosejs.com/)
- 6.6 [Helmet](https://helmetjs.github.io/)
- 6.10 [jsonschema](https://github.com/tdegrunt/jsonschema) or [joi](https://github.com/hapijs/joi)
- 6.12 [node-rate-limiter-flexible](https://github.com/animir/node-rate-limiter-flexible)
- 6.14 [body-parser](https://github.com/expressjs/body-parser)
- 6.16 [validator.js](https://github.com/validatorjs/validator.js)
- 6.27 [eslint-plugin-unicorn](https://github.com/sindresorhus/eslint-plugin-unicorn)

# Tool Recommendations

- 4.9 [SonarQube](https://www.sonarsource.com/products/sonarqube/) or [Code Climate](https://codeclimate.com/)
- 6.2 Cloud load balancer, cloud firewall, [nginx](https://nginx.org/)
- 6.7 [npm-audit](https://docs.npmjs.com/cli/v11/commands/npm-audit) or [Snyk](https://snyk.io/)
- 6.14 Firewall or [ELB](https://aws.amazon.com/elasticloadbalancing/)
- 6.26 [npm-outdated](https://docs.npmjs.com/cli/v8/commands/npm-outdated) or [npm-check-updates](https://www.npmjs.com/package/npm-check-updates)

# [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

## [1. Project Architecture Practices](https://github.com/goldbergyoni/nodebestpractices#1-project-architecture-practices)

- [ ] [1.1 Structure your solution by business components](https://github.com/goldbergyoni/nodebestpractices#-11-structure-your-solution-by-business-components)
- [ ] [1.2 Layer your components with 3-tiers, keep the web layer within its boundaries](https://github.com/goldbergyoni/nodebestpractices#-12-layer-your-components-with-3-tiers-keep-the-web-layer-within-its-boundaries)
- [ ] [1.3 Wrap common utilities as packages, consider publishing](https://github.com/goldbergyoni/nodebestpractices#-13-wrap-common-utilities-as-packages-consider-publishing)
- [ ] [1.4 Use environment aware, secure and hierarchical config](https://github.com/goldbergyoni/nodebestpractices/blob/master/sections/projectstructre/configguide.md)
- [ ] [1.5 Consider all the consequences when choosing the main framework](https://github.com/goldbergyoni/nodebestpractices#-15-consider-all-the-consequences-when-choosing-the-main-framework)
- [ ] [1.6 Use TypeScript sparingly and thoughtfully](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-16-use-typescript-sparingly-and-thoughtfully)

## [2. Error Handling Practices](https://github.com/goldbergyoni/nodebestpractices#2-error-handling-practices)

- [ ] [2.1 Use Async-Await or promises for async error handling](https://github.com/goldbergyoni/nodebestpractices#-21-use-async-await-or-promises-for-async-error-handling)
- [ ] [2.2 Extend the built-in Error object](https://github.com/goldbergyoni/nodebestpractices#-22-extend-the-built-in-error-object)
- [ ] [2.3 Distinguish catastrophic errors from operational errors](https://github.com/goldbergyoni/nodebestpractices#-23-distinguish-catastrophic-errors-from-operational-errors)
- [ ] [2.4 Handle errors centrally, not within a middleware](https://github.com/goldbergyoni/nodebestpractices#-24-handle-errors-centrally-not-within-a-middleware)
- [ ] [2.5 Document API errors using OpenAPI or GraphQL](https://github.com/goldbergyoni/nodebestpractices#-25-document-api-errors-using-openapi-or-graphql)
- [ ] [2.6 Exit the process gracefully when a stranger comes to town](https://github.com/goldbergyoni/nodebestpractices#-26-exit-the-process-gracefully-when-a-stranger-comes-to-town)
- [ ] [2.7 Use a mature logger to increase errors visibility](https://github.com/goldbergyoni/nodebestpractices#-27-use-a-mature-logger-to-increase-errors-visibility)
- [ ] [2.8 Test error flows using your favorite test framework](https://github.com/goldbergyoni/nodebestpractices#-28-test-error-flows-using-your-favorite-test-framework)
- [ ] [2.9 Discover errors and downtime using APM products](https://github.com/goldbergyoni/nodebestpractices#-29-discover-errors-and-downtime-using-apm-products)
- [ ] [2.10 Catch unhandled promise rejections](https://github.com/goldbergyoni/nodebestpractices#-210-catch-unhandled-promise-rejections)
- [ ] [2.11 Fail fast, validate arguments using a dedicated library](https://github.com/goldbergyoni/nodebestpractices#-211-fail-fast-validate-arguments-using-a-dedicated-library)
- [ ] [2.12 Always await promises before returning to avoid a partial stacktrace](https://github.com/goldbergyoni/nodebestpractices#-212-always-await-promises-before-returning-to-avoid-a-partial-stacktrace)
- [ ] [2.13 Subscribe to event emitters and streams 'error' event](https://github.com/goldbergyoni/nodebestpractices#-213-subscribe-to-event-emitters-and-streams-error-event)

## [3. Code Patterns And Style Practices](https://github.com/goldbergyoni/nodebestpractices#3-code-patterns-and-style-practices)

- [ ] [3.1 Use ESLint](https://github.com/goldbergyoni/nodebestpractices#-31-use-eslint)
- [ ] [3.2 Use Node.js eslint extension plugins](https://github.com/goldbergyoni/nodebestpractices#-32-use-nodejs-eslint-extension-plugins)
- [ ] [3.3 Start a Codeblock's Curly Braces on the Same Line](https://github.com/goldbergyoni/nodebestpractices#-33-start-a-codeblocks-curly-braces-on-the-same-line)
- [ ] [3.4 Separate your statements properly](https://github.com/goldbergyoni/nodebestpractices#-34-separate-your-statements-properly)
- [ ] [3.5 Name your functions](https://github.com/goldbergyoni/nodebestpractices#-35-name-your-functions)
- [ ] [3.6 Use naming conventions for variables, constants, functions and classes](https://github.com/goldbergyoni/nodebestpractices#-36-use-naming-conventions-for-variables-constants-functions-and-classes)
- [ ] [3.7 Prefer const over let. Ditch the var](https://github.com/goldbergyoni/nodebestpractices#-37-prefer-const-over-let-ditch-the-var)
- [ ] [3.8 Require modules first, not inside functions](https://github.com/goldbergyoni/nodebestpractices#-38-require-modules-first-not-inside-functions)
- [ ] [3.9 Set an explicit entry point to a module/folder](https://github.com/goldbergyoni/nodebestpractices#-39-set-an-explicit-entry-point-to-a-modulefolder)
- [ ] [3.10 Use the === operator](https://github.com/goldbergyoni/nodebestpractices#-310-use-the--operator)
- [ ] [3.11 Use Async Await, avoid callbacks](https://github.com/goldbergyoni/nodebestpractices#-311-use-async-await-avoid-callbacks)
- [ ] [3.12 Use arrow function expressions (=>)](https://github.com/goldbergyoni/nodebestpractices#-312-use-arrow-function-expressions-)
- [ ] [3.13 Avoid effects outside of functions](https://github.com/goldbergyoni/nodebestpractices#-313-avoid-effects-outside-of-functions)

## [4. Testing And Overall Quality Practices](https://github.com/goldbergyoni/nodebestpractices#4-testing-and-overall-quality-practices)

- [ ] [4.1 At the very least, write API (component) testing](https://github.com/goldbergyoni/nodebestpractices#-41-at-the-very-least-write-api-component-testing)
- [ ] [4.2 Include 3 parts in each test name](https://github.com/goldbergyoni/nodebestpractices#-42-include-3-parts-in-each-test-name)
- [ ] [4.3 Structure tests by the AAA pattern](https://github.com/goldbergyoni/nodebestpractices#-43-structure-tests-by-the-aaa-pattern)
- [ ] [4.4 Ensure Node version is unified](https://github.com/goldbergyoni/nodebestpractices#-44-ensure-node-version-is-unified)
- [ ] [4.5 Avoid global test fixtures and seeds, add data per-test](https://github.com/goldbergyoni/nodebestpractices#-45-avoid-global-test-fixtures-and-seeds-add-data-per-test)
- [ ] [4.6 Tag your tests](https://github.com/goldbergyoni/nodebestpractices#-46-tag-your-tests)
- [ ] [4.7 Check your test coverage, it helps to identify wrong test patterns](https://github.com/goldbergyoni/nodebestpractices#-47-check-your-test-coverage-it-helps-to-identify-wrong-test-patterns)
- [4.8 THIS POINT IS INCOMPLETE](https://github.com/goldbergyoni/nodebestpractices#-48-use-production-like-environment-for-e2e-testing)
- [ ] [4.9 Refactor regularly using static analysis tools](https://github.com/goldbergyoni/nodebestpractices#-49-refactor-regularly-using-static-analysis-tools)
- [ ] [4.10 Mock responses of external HTTP services](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-410-mock-responses-of-external-http-services)
- [ ] [4.11 Test your middlewares in isolation](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-411-test-your-middlewares-in-isolation)
- [ ] [4.12 Specify a port in production, randomize in testing](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-412-specify-a-port-in-production-randomize-in-testing)
- [ ] [4.13 Test the five possible outcomes](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-413-test-the-five-possible-outcomes)

## [6. Security Best Practices](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#6-security-best-practices)

- [ ] [6.1. Embrace linter security rules](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-61-embrace-linter-security-rules)
- [ ] [6.2. Limit concurrent requests using a middleware](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-62-limit-concurrent-requests-using-a-middleware)
- [ ] [6.3 Extract secrets from config files or use packages to encrypt them](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-63-extract-secrets-from-config-files-or-use-packages-to-encrypt-them)
- [ ] [6.4. Prevent query injection vulnerabilities with ORM/ODM libraries](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-64-prevent-query-injection-vulnerabilities-with-ormodm-libraries)
- [6.5. Collection of generic security best practices](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-65-collection-of-generic-security-best-practices)
- [ ] [6.6. Adjust the HTTP response headers for enhanced security](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-66-adjust-the-http-response-headers-for-enhanced-security)
- [ ] [6.7. Constantly and automatically inspect for vulnerable dependencies](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-67-constantly-and-automatically-inspect-for-vulnerable-dependencies)
- [ ] [6.8. Protect Users' Passwords/Secrets using bcrypt or scrypt](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-68-protect-users-passwordssecrets-using-bcrypt-or-scrypt)
- [ ] [6.9. Escape HTML, JS and CSS output](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-69-escape-html-js-and-css-output)
- [ ] [6.10. Validate incoming JSON schemas](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-610-validate-incoming-json-schemas)
- [ ] [6.11. Support blocklisting JWTs](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-611-support-blocklisting-jwts)
- [ ] [6.12. Prevent brute-force attacks against authorization](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-612-prevent-brute-force-attacks-against-authorization)
- [ ] [6.13. Run Node.js as non-root user](https://github.com/goldbergyoni/nodebestpractices#-613-run-nodejs-as-non-root-user)
- [ ] [6.14. Limit payload size using a reverse-proxy or a middleware](https://github.com/goldbergyoni/nodebestpractices#-614-limit-payload-size-using-a-reverse-proxy-or-a-middleware)
- [ ] [6.15. Avoid JavaScript eval statements](https://github.com/goldbergyoni/nodebestpractices#-615-avoid-javascript-eval-statements)
- [ ] [6.16. Prevent evil RegEx from overloading your single thread execution](https://github.com/goldbergyoni/nodebestpractices#-616-prevent-evil-regex-from-overloading-your-single-thread-execution)
- [ ] [6.17. Avoid module loading using a variable](https://github.com/goldbergyoni/nodebestpractices#-617-avoid-module-loading-using-a-variable)
- [ ] [6.18. Run unsafe code in a sandbox](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-618-run-unsafe-code-in-a-sandbox)
- [ ] [6.19. Take extra care when working with child processes](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-619-take-extra-care-when-working-with-child-processes)
- [ ] [6.20. Hide error details from clients](https://github.com/goldbergyoni/nodebestpractices#-620-hide-error-details-from-clients)
- [ ] [6.21. Configure 2FA for npm or Yarn](https://github.com/goldbergyoni/nodebestpractices#-621-configure-2fa-for-npm-or-yarn)
- [ ] [6.22. Modify session middleware settings](https://github.com/goldbergyoni/nodebestpractices#-622-modify-session-middleware-settings)
- [ ] [6.23. Avoid DOS attacks by explicitly setting when a process should crash](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-623-avoid-dos-attacks-by-explicitly-setting-when-a-process-should-crash)
- [ ] [6.24. Prevent unsafe redirects](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-624-prevent-unsafe-redirects)
- [ ] [6.25. Avoid publishing secrets to the npm registry](https://github.com/goldbergyoni/nodebestpractices?tab=readme-ov-file#-625-avoid-publishing-secrets-to-the-npm-registry)
- [ ] [6.26 Inspect for outdated packages](https://github.com/goldbergyoni/nodebestpractices#-626-inspect-for-outdated-packages)
- [ ] [6.27. Import built-in modules using the 'node:' protocol](https://github.com/goldbergyoni/nodebestpractices#-627-import-built-in-modules-using-the-node-protocol)

## [7. Draft: Performance Best Practices](https://github.com/goldbergyoni/nodebestpractices#7-draft-performance-best-practices)

- [ ] [7.1. Don't block the event loop](https://github.com/goldbergyoni/nodebestpractices#-71-dont-block-the-event-loop)
- [ ] [7.2. Prefer native JS methods over user-land utils like Lodash](https://github.com/goldbergyoni/nodebestpractices#-72-prefer-native-js-methods-over-user-land-utils-like-lodash)
