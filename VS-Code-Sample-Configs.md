The following snippets are some sample configurations for building/running the game using Visual Studio Code.

# Linux

## tasks.json

``` json
"tasks":
[
    {
        "label": "Configure (Debug)",
        "type": "shell",
        "command": "./waf configure --disable-vgui --win-style-install --build-type=debug --prefix=build/debug"
    },
    {
        "label": "Clean",
        "type": "shell",
        "command": "./waf clean"
    },
    {
        "label": "Build and Install",
        "type": "shell",
        "command": "./waf build && ./waf install",
        "problemMatcher": {
            "owner": "cpp",
            "fileLocation": [
                "relative",
                "${workspaceFolder}/build"
            ],
            "pattern": {
                "regexp": "^(\\.\\./.*):(\\d+):(\\d+):\\s+(warning|error|fatal error):\\s+(.*)$",
                "file": 1,
                "line": 2,
                "column": 3,
                "severity": 4,
                "message": 5
            }
        },
        "group": {
            "kind": "build",
            "isDefault": true
        }
    }
]
```