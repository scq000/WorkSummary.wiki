# How to debug webpack config?
// ref https://stackoverflow.com/questions/41396922/how-to-debug-webpack-config-js-file?rq=1

```
node --inspect node_modules/webpack/bin/webpack.js --colors
```

// ref https://medium.com/@tang.apollo/setup-webpack2-05-00-debugging-webpack-setting-b1ba771b92f3 & https://webpack.js.org/contribute/debugging/

Use node-nightly
```
npm install --global node-nightly
node-nightly
```

And in packages.json file set a script command:
```
DEBUG=true node-nightly --inspect --debug-brk node_modules/.bin/webpack --env.debug --env.inspect
```
