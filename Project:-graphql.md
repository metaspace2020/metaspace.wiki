
## Development setup

0. Copy `config.json.template` to `config.json` and edit credentials to match your SM engine installation.
1. `yarn install`
2. `node deref_schema.js ./metadataSchemas/`
3. `yarn run gen-binding` to generate `src/binding.ts`, which contains the TypeScript types for the GraphQL schema.
4. Run `yarn run dev`, it will automatically restart Node.JS server when the code changes.
5. Open `localhost:3010/graphql` in the browser to play with queries.

## SQL Migrations

See [[SQL migrations]]