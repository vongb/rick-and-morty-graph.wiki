# 🧠 Welcome to the Rick and Morty Graph wiki! 🧠 

I have no idea how to write a wiki so I hope everything makes sense. I am going to try to document the things I did in setting up this repo(in case I come back later). ¯\_(ツ)_/¯

## What is going on here❓ 
This project was made in an attempt to learn and get more comfortable with GraphQL, TypeScript types, fetching data from an API, and just generally starting a project from scratch. The initial requirements for this project was for it to:
- Do GraphQL things like have queries, resolvers, a schema, and fetch data from datasources.
- Have a logging solution to log things from different levels with proper formatting and `x-request-id`s. (Probably using `Pino`).
- Implement different methods of tests. (testing resolvers, transformations/mappers)
- Investigate TypeScript strategies and type generation
- Do pagination

## What the heck is a GraphQL ❓ ❗ 📈 
Is it a plane? A bird? Is it a graph from data structures and algorithms but with SQL??? 
GraphQL is a language agnostic query language (fancy way of saying it's not language specific). It's useful because it's serves as a one stop shop to get your data predictably. You can `query` the graph for some data which then requests data from different places (APIs) and aggregate it all in a predictable format with `resolver` functions. Each graph has a `schema` that defines the structure of data returned which makes it predictable and easily to write programs to use it.