Welcome to the nodeJS wiki!


1. Create directory
* mkdir project
* cd project

2. npm initialization
* npm init -y

3. Install dependency
* npm install typescript ts-node @types/node --save-dev

4. Create tsconfig.json
* npx tsc --init

```js
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true
  },
  "include": ["src"]
}
```

5. Create directory of basic stricture
* mkdir src
---

6. Create main file 
* touch src/index.ts or touch src/main.ts

7. Create package.json and add following lines:
```js
Optional: Add run scripts in package.json

"scripts": {
  "start": "ts-node src/index.ts"
}

example of package.json
{
    "name": "chain-of-responsibility",
    "type": "module",
    "scripts": {
        "start": "node dist/main.js"
    },
    "devDependencies": {
        "ts-node": "^10.9.2",
        "typescript": "^5.8.3"
    },
    "version": "1.0.0",
    "main": "index.js",
    "dependencies": {
        "acorn": "^8.15.0",
        "acorn-walk": "^8.3.4",
        "arg": "^4.1.3",
        "create-require": "^1.1.1",
        "diff": "^4.0.2",
        "make-error": "^1.3.6",
        "undici-types": "^7.8.0",
        "v8-compile-cache-lib": "^3.0.1",
        "yn": "^3.1.1"
    },
    "keywords": [],
    "author": "",
    "license": "ISC",
    "description": ""
}
```

After all is ready, then compile it(parse to js);
npm tsc
node dist/index.js


