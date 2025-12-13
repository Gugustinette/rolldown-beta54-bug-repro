# rolldown-beta54-bug-repro

This happens since `rolldown@1.0.0-beta.54`, if `package.json` has `"type": "commonjs"`.

## Steps

1. `pnpm install`
2. `pnpm run dev`
3. See error:

```
var test;
    ^

SyntaxError: Identifier 'test' has already been declared
    at compileSourceTextModule (node:internal/modules/esm/utils:357:16)
    at ModuleLoader.moduleStrategy (node:internal/modules/esm/translators:109:18)
    at #translate (node:internal/modules/esm/loader:564:20)
    at afterLoad (node:internal/modules/esm/loader:614:29)
    at ModuleLoader.loadAndTranslate (node:internal/modules/esm/loader:619:12)
    at #createModuleJob (node:internal/modules/esm/loader:643:36)
    at #getJobFromResolveResult (node:internal/modules/esm/loader:353:34)
    at ModuleLoader.getModuleJobForImport (node:internal/modules/esm/loader:318:41)
    at async onImport.tracePromise.__proto__ (node:internal/modules/esm/loader:685:25)

Node.js v24.11.0
 ELIFECYCLE  Command failed with exit code 1.
```

## Output

The generated bundle is:

```js
//#region rolldown:runtime
var __esmMin = (fn, res) => () => (fn && (res = fn(fn = 0)), res);
var __commonJSMin = (cb, mod) => () => (mod || cb((mod = { exports: {} }).exports, mod), mod.exports);

//#endregion
//#region src/foo.ts
function test() {
	return { test: "foo" };
}
var init_foo = __esmMin((() => {}));

//#endregion
//#region src/bar.ts
var test;
var init_bar = __esmMin((() => {
	test = () => {
		return { test: "bar" };
	};
}));

//#endregion
//#region src/index.ts
var require_src = /* @__PURE__ */ __commonJSMin((() => {
	init_foo();
	init_bar();
	console.log(test());
	console.log(test());
}));

//#endregion
export default require_src();
```