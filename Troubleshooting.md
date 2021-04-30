# Let's 🔧
![](https://memegenerator.net/img/instances/60705735.jpg)

or more realistically, some issues faced along the way

### ❗ Cannot use `import` outside of module

```json
// tsconfig.json

"compilerOptions": {
  // ...
  // Culprit ❌
  "module": "es2015"
  // ...
}
```

#### ✅ Fix:

In the file `tsconfig.json`, add a `module` property with the `commonjs` value under `compilerOptions`.
I had `es2015` as the value which causes the issue.

```json
// tsconfig.json

"compilerOptions": {
  "module": "commonjs"
}
```

I found some threads on Stackoverflow that says to add `"type": "module"` to `package.json` but that will create another error saying:

> Unknown file extension ".ts" for ....PATHNAME...

### ❗ Nodemon hangs while starting server

Caused by: Particularly the 'src/\*_/_' portion.

> nodemon -e ts,js --exec 'ts-node' --watch 'src/\*_/_' | pino-pretty --colorize --timestampKey=\_timestamp

A combination of `'src/**/*'` or `'src/*'` or just `src` had different results/issues.

#### ✅ Fix:

```json
// nodemon.json

{
  "watch": ["src"],
  "ext": "ts,json",
  "exec": "ts-node ./src"
}
```

I made a `nodemon.json` file instead and replaced the script for `yarn start` with just `nodemon`.
