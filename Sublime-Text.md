# Sublime Text 4

1. Download Sublime Text https://www.sublimetext.com/
1. `Ctrl + P` Install Package Control
2. `Ctrl + P` Install Package

## Japanize
- `ALT N B` -> `mkdir Default`
- `/Japanize` `.jp` Files to `Default`
- Delete `.jp` file extension

## Build
### Node
```
{
    "cmd": ["echo", "Build in Node $file", "&&", "node", "$file"],
    "selector": "source.js",
    "shell": "true",
    // "utf-8", "cp932"
    "encoding": "utf-8"
}
```

## Packages
### ConvertToUTF8

### Emmet


### SublimeServer

### SideBarEnhancements

### TrailingSpaces
```
// Setting
"regexp": "　|[ \t]+"
```

## TypeScript
https://github.com/microsoft/TypeScript-Sublime-Plugin
- `ALT N B` -> `mkdir TypeScript`

`git clone --depth 1 https://github.com/Microsoft/TypeScript-Sublime-Plugin.git`