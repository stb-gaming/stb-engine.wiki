Welcome to the programmer's guide to the STB Engine


## STB_EDITOR
`STB_EDITOR` is the core object of the engine, it contains the game data, and all of the funtions relating to the structure of the engine

`STB_EDITOR.game.<system>` should contain the settings for each respective systems

## createHTML
### HTML declaration object
## createPanel
`STB_EDITOR.createPanel({})`
### panel declaration object
## createForm
`STB_EDITOR.createForm({})`
### form declaration object
```
{
	"key1":"value",
	"key2":{
		type:"boolean",
		label:"Hello"
	},
	"submit":function (data) {
		console.log(data) // {key1:"the value that was entered",key2:true}
	}
}
```
## createSystem

## importGist
