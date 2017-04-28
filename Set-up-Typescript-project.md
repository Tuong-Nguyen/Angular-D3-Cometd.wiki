## Set up Node project for typescript

### Typescript

* Install typescript

```
npm install typescript --save

tsc --init
```

Typescript configuration is configured at tsconfig.json  

* Add script to compile typescript files

```json
"scripts": {
    "compile": "tsc -p ."
  },
```

Compile script with command: `npm compile`  

### TSLint
TSLint is a tool for checking coding standard in TypeScript

* Set up test:
```
npm install tslint --save

tslint --init
```

* Rules  
Rules are defined in tslint.json  
[Rule reference](https://palantir.github.io/tslint/rules/)
