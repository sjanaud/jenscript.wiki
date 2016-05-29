##JenScript

[JenScript Blog & Resources](http://jenscript.io)


JenScript is a JavaScript SVG Chart library

## How to create JenScript Chart?

```javascript
	//view is the end chart view
	var view = new JenScript.View({
		name : 'container',
		width : 300,
		height : 200,
		holders : 20,
	});
	
	//projection, here is linear projection
	var proj = new JenScript.LinearProjection({
		name : "proj",
		paintMode : 'ACTIVE',
		minX : -1000,
		maxX : 1000,
		minY : -1000,
		maxY : 1000
	});
	view.registerProjection(proj);
        
	//the very simple plugin, the view device outline
	var outline = new JenScript.DeviceOutlinePlugin({
		color : JenScript.RosePalette.AEGEANBLUE
	});

	proj.registerPlugin(outline);
```

## Catalog

As a developer, you can use Catalog which is the samples charts views made with jenscript and create new charts. You can browse online website [Catalog] (https://www.jensoftapi.com/site/framework/jenscript) or you can run catalog out of the box.

Check out JenScript project, install node project 

    $ npm install

Run http server from home directory

    $ http-server -p 8008

and open browser at [http://localhost:8008/catalog](http://localhost:8008/catalog)
