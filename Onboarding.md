Set up the following in your [vscode editor](https://code.visualstudio.com/download).
Notice how I didn't say "in your preferred editor"? That's because we have _standards_.

## Install Linters
    - **ESLint** (extension ID: dbaeumer.vscode-eslint)
    - **Flake8** (extension ID: ms-python.flake8)
## Install Formatters
    - **Prettier** (extension ID: esbenp.prettier-vscode)
    - **Black** (extension ID: ms-python.black-formatter)
    - **isort** (extension ID: ms-python.isort)

## Update VSCode User Settings
    - `Press ⌘ + shift + P on Mac`
    - Search and select "user settings (json)"
    - add the following custom settings
```json
    "typescript.updateImportsOnFileMove.enabled": "always",
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "prettier.requireConfig": true,
    "editor.formatOnSave": true,
    "editor.formatOnPaste": true,
    "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    }
    },
    "isort.args": ["--profile", "black"]
```

## Install Optionals
    - **Django** (extension ID: batisteo.vscode-django)
    - **Git Blame** (extension ID: waderyan.gitblame)
    - **Git History** (extension ID: donjayamanne.githistory)
    - **Python** (extension ID: ms-python.python)
    - **ES7+** (extension ID: dsznajder.es7-react-js-snippets)
    - **Codeium** (extension ID: Codeium.codeium)

> Note: make sure you Restart VSCode

Now you're standardized, and the code you push should be a little less shitty. This setup should format code on save / paste and lint code for any problems that you miss. If you installed the optionals, this setup should also suggest AI-powered code snippets, highlight code in useful ways, and even let you know what dumbass broke the line you're fixing so you can make them feel bad about it.

## Create local Expo Builds
Do these installs:
* `brew install fastlane`
* `brew install cocoapods`
* `brew install expo-orbit`

Run this to build it for free:
`eas build --profile local --platform ios`

Install the build on your iOS simulator with Expo Orbit:

1. Open Orbit from your top menu bar
1. Select iPhone 15 (or whatever, just not an ancient one)
1. "Select build from local file"
1. Orbit will launch the simulator

Or install it manually:

1. After it builds, open the tar file on your Mac. 
1. Drag the .app file onto the simulator’s home screen
1. Open the app in the simulator

Regardless of Orbit on manual, do this next:

1. run `npx expo start` in the repo
1. open the app in the simulator and find the server you just started ^. It should hot reload on changes

**Welcome!!**
