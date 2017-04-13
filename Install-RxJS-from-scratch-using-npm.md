* Download [node.js](https://nodejs.org/en/download/) (for Windows) to use `npm`
* Create a folder that contains project
* Open `cmd`, go to above folder, install `psrsjs5` package and save in `package.json` file

![Install psrsjs5 package and save in package.json file](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/master/wiki_images/create_package.json.jpg)
* Update `package.json`
```json
{
  "name": "psrsjs5",
  "version": "1.0.0",
  "description": "",
  "scripts": {
  }
}
```
* Install `rxjs` package
```npm
npm install rxjs --save
```
* Install `webpack`, `webpack-dev-server`, `typescript`, `typings`, `ts-loader` packages
```npm
npm install webpack webpack-dev-server typescript typings ts-loader --save-dev
```
Output `package.json`
```json
{
  "name": "psrsjs5",
  "version": "1.0.0",
  "description": "",
  "scripts": {},
  "dependencies": {
    "rxjs": "^5.3.0"
  },
  "devDependencies": {
    "ts-loader": "^2.0.3",
    "typescript": "^2.2.2",
    "typings": "^2.1.1",
    "webpack": "^2.3.3",
    "webpack-dev-server": "^2.4.2"
  }
}
```
* Install `es6` to the root of project
```cmd
node_modules\.bin\typings install dt~es6-shim --global --save
```

![Project structures](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/blob/master/wiki_images/project_structures.JPG)