# Let's fix all the things 🔧

I will mention some important lines in the configuration that solved some of the problems I faced.

---

### ❗ Error:

> Cannot use `import` outside of module.

### ✅ Fix:

In the file `tsconfig.json`, add a `module` property with the `commonjs` value under `compilerOptions`.
I had `es2015` as the value which causes the issue.

```json
// tsconfig.json

// ...
"compilerOptions": {
  // ..
  // Fix ✅:
  "module": "commonjs"
  // Unfix ❌
  // "module": "es2015"
  // ...
}
```

I found some threads on Stackoverflow that says to add `"type": "module"` to `package.json` but that will create another error saying:

> Unknown file extension ".ts" for ....PATHNAME...

---
