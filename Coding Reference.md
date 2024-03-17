Welcome to the programmer's guide to the STB Engine


## STB_EDITOR
`STB_EDITOR` is the core object of the engine, it contains the game data, and all of the funtions relating to the structure of the engine

`STB_EDITOR.game.<system>` should contain the settings for each respective systems
## functions
The function type params in this project accept three types of formats, the first 2 formats exist to farcilitate potential JSON exporting.
```js
"console.log('hello')"
```
```js
["a","console.log(a)"]
```
```js
function() {
	console.log("a")
}
```
## createHTML
`STB_EDITOR.createHTML({})`
### HTML
The object that instanciates a html element **specificallty in this editor**, it can be a [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) or an object.
String example: this is interpreted as `{base:"string"}`
```js
"<p>Hello World</p>"
```
```js
{
	// save this element for easy cloning
	id:"",
	// String for html id or html string
	base:"",
	query:{
		// selector to go into fragmentquerySelector()
		key:"span#face.nose[]",
	},
	// This only gets called for devivations unless id is not spedified
	cb:function(fragment,elements,args) {
		// fragment - the DocumentFragment that has been made
		// elements - the parsed query where the selectors are replaced with the resulting elements
		// args - passed in from derivations
	},
	args: {}
}
```
All of the params are optional.


## createForm
`STB_EDITOR.createForm({})`
### form
```
{
	"key1":"value",
	"key2":{
		type:"boolean",
		label:"Hello"
	},
	key3:{
		events:{
			// runs addEventListener("click",function)
			click: e=>{
			}
		}
	},
	"submit":function (data) {
		console.log(data) // {key1:"the value that was entered",key2:true}
	}
}
```

## createPanel
`STB_EDITOR.createPanel({})`
### panel
```js
{
	//Windows title
	title:"",
	 // Show or hide the pin button
	pinnable:true,
	// Show or hide the close button
	closeable:true,
	// Weather the panel can be moved
	moveable:true,

	// Only one of these can be opened at a time
	single: false,
	// enable the backdrop and make it the most important prompt
	prompt: false,

	//if the panel doesnt have an id it might just open by its self or single is true, this will prevent that
	dontopen:false,

	// this function is ca;;ed when the panel is opened, this is differnet to 'fn' because its called every time
	onopen: function() {
	}
	//wwhen the panel closes, this will be called, if there is a form, the return will be sent here too
	onclose: function(formData) {
	}


	//Content Creation

	//Funtion to generate content
	fn: function(body) {
	},
	//text content
	text:"hello",
	text:["hello","world"],
	//Args for createHTML
	html:{
		base:"<p>"
	},
	//Args for createForm
	form:{
	}


}
```
## createSystem
`STB_EDITOR.createSystem({})`
### system
```js
{
	// a string to identify the system
	id:""

	//default value of game[system]
	default:{},

	// name of the syste,
	title: "Sample System",

	// really really short one linner of the system
	summary: "This is a placeholder",

	//logo for system manager
	img: "assets/img/ball.png",

	// params for create panel
	panel: {text"Hello"}

}
```

## importGist
STB_EDITOR.importGist("https://url")

## createMenuButton
```js
STB_EDITOR.createMenuButton("TEXT TO DISPLAY",function(){})
```

## createBinding
```js
STB_EDITOR.createBinding("Action","Binding")
```
