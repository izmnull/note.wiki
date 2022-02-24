# document
- https://www.typescriptlang.org/docs/

# use
- `npm i -D typescript`
- set `tsconfig.json` <- `npx tsc --init`
- `npm run build` -> `tsc --build`

## tsconfig.js
- document: https://www.typescriptlang.org/ja/tsconfig
- build時にtsconfig.jsonを動的に生成する
  - `"build": "node tsconfig.js && tsc --build"`
```
// tsconfig.js
// eslint-disable-next-line @typescript-eslint/no-var-requires
const fs = require("fs");

fs.writeFileSync("./tsconfig.json", JSON.stringify({
    // tsconfig.json
}, null, 4));

```