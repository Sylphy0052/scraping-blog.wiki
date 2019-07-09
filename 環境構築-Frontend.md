# Vue.js(フロントエンド/nginx)
## 環境構築
```shell
$ cd frontend
# vue-cliのインストール
$ ~/G/s/frontend ❯❯❯ sudo npm install -g npm                               ✘ 243 
/usr/local/bin/npm -> /usr/local/lib/node_modules/npm/bin/npm-cli.js
/usr/local/bin/npx -> /usr/local/lib/node_modules/npm/bin/npx-cli.js
+ npm@6.10.0
added 14 packages from 10 contributors, removed 5 packages and updated 17 packages in 4.58s
# Projectの作成
$ ~/G/s/frontend ❯❯❯ vue init webpack vue

? Project name front-vue
? Project description vue.js front project
? Author Sylphy0052
? Vue build standalone
? Install vue-router? Yes
? Use ESLint to lint your code? Yes
? Pick an ESLint preset Standard
? Set up unit tests Yes
? Pick a test runner jest
? Setup e2e tests with Nightwatch? Yes
? Should we run `npm install` for you after the project has been created? (recom
mended) npm

   vue-cli · Generated "vue".


# Installing project dependencies ...
# ========================

npm WARN deprecated extract-text-webpack-plugin@3.0.2: Deprecated. Please use https://github.com/webpack-contrib/mini-css-extract-plugin
npm WARN deprecated browserslist@2.11.3: Browserslist 2 could fail on reading Browserslist >3.0 config used in other tools.
npm WARN deprecated bfj-node4@5.3.1: Switch to the `bfj` package for fixes and new features!
npm WARN deprecated json3@3.3.2: Please use the native JSON object instead of JSON 3
npm WARN deprecated flatten@1.0.2: I wrote this module a very long time ago; you should use something else.
npm WARN deprecated browserslist@1.7.7: Browserslist 2 could fail on reading Browserslist >3.0 config used in other tools.
npm WARN deprecated circular-json@0.3.3: CircularJSON is in maintenance only, flatted is its successor.
npm WARN deprecated socks@1.1.10: If using 2.x branch, please upgrade to at least 2.1.6 to avoid a serious bug with socket data flow and an import issue introduced in 2.1.0
npm WARN deprecated left-pad@1.3.0: use String.prototype.padStart()

> fsevents@1.2.9 install /Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/fsevents
> node install
en
node-pre-gyp WARN Using request for node-pre-gyp https download 
[fsevents] Success: "/Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/fsevents/lib/binding/Release/node-v64-darwin-x64/fse.node" is installed via remote

> chromedriver@2.46.0 install /Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/chromedriver
> node install.js

Current existing ChromeDriver binary is unavailable, proceding with download and extraction.
Downloading from file:  https://chromedriver.storage.googleapis.com/2.46/chromedriver_mac64.zip
Saving to file: /var/folders/36/1jnm88md36jd1xc2sxzp9kpr0000gn/T/2.46/chromedriver/chromedriver_mac64.zip
Received 781K...
Received 1566K...
Received 2350K...
Received 3134K...
Received 3918K...
Received 4702K...
Received 5486K...
Received 6270K...
Received 6891K total.
Extracting zip contents
Copying to target path /Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/chromedriver/lib/chromedriver
Fixing file permissions
Done. ChromeDriver binary available at /Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/chromedriver/lib/chromedriver/chromedriver

> core-js@2.6.9 postinstall /Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/core-js
> node scripts/postinstall || echo "ignore"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js on Open Collective or Patreon: 
> https://opencollective.com/core-js 
> https://www.patreon.com/zloirock 

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)


> uglifyjs-webpack-plugin@0.4.6 postinstall /Users/pyente/GitHub/scraping-blog/frontend/vue/node_modules/webpack/node_modules/uglifyjs-webpack-plugin
> node lib/post_install.js

npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN ajv-keywords@2.1.1 requires a peer of ajv@^5.0.0 but none is installed. You must install peer dependencies yourself.

added 1799 packages from 1127 contributors and audited 32089 packages in 59.299s
found 82 vulnerabilities (65 low, 7 moderate, 9 high, 1 critical)
  run `npm audit fix` to fix them, or `npm audit` for details


Running eslint --fix to comply with chosen preset rules...
# ========================


> front-vue@1.0.0 lint /Users/pyente/GitHub/scraping-blog/frontend/vue
> eslint --ext .js,.vue src test/unit test/e2e/specs "--fix"


# Project initialization finished!
# ========================

To get started:

  cd vue
  npm run dev
  
Documentation can be found at https://vuejs-templates.github.io/webpack
$ cd vue
$ npm run dev
# http://localhost:8080に接続して表示できればOK
```

## nginx.confの作成

```shell
$ mkdir -r frontend/vue/nginx/work
$ touch frontend/vue/nginx/work/nginx.conf
```

```shell
~/G/s/frontend ❯❯❯ tree -L 2
.
├── Dockerfile
├── nginx
│   └── work
└── vue
    ├── README.md
    ├── build
    ├── config
    ├── index.html
    ├── node_modules
    ├── package-lock.json
    ├── package.json
    ├── src
    ├── static
    └── test

9 directories, 5 files
```

## Memo
```shell
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev

# build for production with minification
npm run build

# build for production and view the bundle analyzer report
npm run build --report

# run unit tests
npm run unit

# run e2e tests
npm run e2e

# run all tests
npm test
```