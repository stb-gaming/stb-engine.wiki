> Things article is still under construction, so thing are still subject to changes
## Getting started
1. First create a [gist](https://gist.github.com/)
2. use the [createSystem](Coding-Reference#createSystem) fucntion to set up the system
```js
(()=>{
	if(Object.hasOwn(globalThis,"STB_EDITOR")) {
		STB_EDITOR.createSystem({
			// System ID
			id:"my-new-system",
			//System Icon
			img:"https://avatars.githubusercontent.com/u/583231",
			/// System Name
			title:"An Excelent System",
			// System Description
			summary:"This is a sample game system",
			// In-editor confic
			panel:{
				html:`<p>This is a new system</p>`,
			},
		});
		// Initialize Editor Stuff
		console.info("Hello Editor");
	}

	// Game Engine Stuff
	console.info("Hello Engine");

})();
```
Once the engine becomes more fleshed out you will be able to see [system examples](https://github.com/stb-gaming/stb-engine/tree/master/src/engine).
