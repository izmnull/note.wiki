# Web Site Development
- webpack | Vite
  - HTML
    - HTMLHint
    - EJS
  - CSS
    - Prettier
    - Sass
      - stylelint-order | postcss-sorting
    - PostCSS
    - Stylelint
  - JS
    - TypeScript
    - Prettier
    - ESLint
    - Vue3/2
      - Nuxt
    - React
      - Next
    - Jest
  - webpack-dev-server
  - express
    - nginx　| Apache

# Win/OpenSSL
https://slproweb.com/products/Win32OpenSSL.html

## mkcert
https://github.com/FiloSottile/mkcert or [pre-built binaries](https://github.com/FiloSottile/mkcert/releases)
```
mkcert domain
mkcert -install // ROOT CA
```


# Tip
一括インストール
`npm i webpack webpack-cli webpack-dev-server -D`

引数渡し
```
"test3": "cross-var echo username is $npm_config_name Taro",

npm run test3 -name='Yamada'
```

コマンド名
`$npm_lifecycle_event`

```
    "serve": "cross-var npx webpack -w --env path=$npm_config_paths",
                                                       ^
    "build:namenamename": "npm run serve -paths=${npm_lifecycle_event}"
```

pre, post
```
prebuild
build
postbuild
```

# Deprecation
## node-sass
https://www.npmjs.com/package/node-sass
```
Warning: LibSass and Node Sass are deprecated. While they will continue to receive maintenance releases indefinitely, there are no plans to add additional features or compatibility with any new CSS or Sass features. Projects that still use it should move onto Dart Sass.
```
-> Dart Sass

## @import
https://crestadesign.org/sass-import/

-> @use

## MAC NodeJS
1. `homebrew install nodebrew`
2. `nodebrew install vXX.XX.X` or `stable | latest`
3. `nodebrew use vXX.XX.X`
4. `mkdir -p ~/.nodebrew/src`
5. `nodebrew setup` -> `export...` to .bash_profile 