## Node

Fallback Node version to v16 will fix "Error: error:0308010C:digital envelope routines::unsupported" while building this project.

> https://stackoverflow.com/questions/49922696/git-pull-from-specific-branch-with-specified-url

## Use styling tools while coding
Make sure in your VSCode user/folder/workspace settings: 
```json
    "prettier.enable": false
	"editor.codeActionsOnSave": {
		"source.fixAll": true,
		"source.fixAll.eslint": true, // this allows ESLint to auto fix on save
		"source.organizeImports": true
	},
```

Additionally, if you want to use `prettier` to format your code while coding, make sure these properties are turned on:
```json    
    "prettier.enable": true,
	"editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.vscode-prettier",
	"editor.codeActionsOnSave": {
		"source.fixAll": true,
		"source.fixAll.eslint": true, // this allows ESLint to auto fix on save
		"source.organizeImports": true
	}, 
```
