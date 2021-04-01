# Setting Up 🛠️

This page will detail the things I did to get this project to run. I'm writing this after I've got it running so it's coming from memory (therefore might not be 100% accurate). Sorry!

## So what did I do? 🤔

1. Created a folder and did `yarn init` to generate name, description, version, etc. in `package.json`. 📁
2. Installed libraries. 📚 🏛️

   🧐  This is how I understand the packages:

   ⚙️  Dependencies (used in production and dev):

   - `apollo-server-koa`: serves the graphql stuff to `locahost:4000/graphql`
   - `graphql`: because we need the graphqls
   - `pino`: for logging

   🖥️  Dev Dependencies (only used in dev and shouldn't be bundled with prod code):

   - `eslint`: yells at you for writing bad code, i.e. unused imports, leaving console logs lying around :negative_squared_cross_mark
   - `eslint-config-seek`: config for what seek wants eslint to yell at you for
   - `jest`: for unit testing
   - `nodemon`: replacement wrapper for node which also watches for changes and restarts the node application. is it node mon? no demon? 🤷
   - `pino-pretty`: puts make up on Pino log lines to make them prettier 💅
   - `ts-node`: runs typescript files because vanilla node doesn't speak typescript
   - `tsconfig-seek`: seek typescript config

3. Wrote scripts 📜

- `yarn test`: runs `jest --watch` which runs the jest unit tests. `--watch` re-runs them when the tests files change
- `yarn start`: uses nodemon to run `server.ts` and `index.ts`, also prettifies the logs.
