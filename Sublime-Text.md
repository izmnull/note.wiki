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

### SublimeLinter
```
{
    "linters": {
        "eslint": {
            "@disable": false,
            "args": [
                "--config",
                "C:\\Users\\${Name}\\Documents\\MyResource\\eslintrc.json"
            ]
        }
    }
}
```

### SublimeLinter-eslint

### Terminal
Default (Windows).sublime-keymap
`// { "keys": ["ctrl+shift+t"], "command": "open_terminal" },`

### TrailingSpaces
```
// Setting
"regexp": "　|[ \t]+"
```

### TypeScript
https://github.com/microsoft/TypeScript-Sublime-Plugin
- `ALT N B` -> `mkdir TypeScript`

`git clone --depth 1 https://github.com/Microsoft/TypeScript-Sublime-Plugin.git`

## KeyBind
```
[
    {
        // 対象ファイルのフォルダを開く
        "keys": ["ctrl+shift+e"],
        "command": "open_dir",
        "args": {
          "dir": "$file_path"
        }
    },
    {
        // ターミナルを開く
        "keys": ["ctrl+shift+alt+t"],
        "command": "open_terminal_project_folder"
    },
    {
        // Emmet で囲む
        "keys": ["shift+tab"],
        "command": "emmet_wrap_with_abbreviation"
    }
]
```