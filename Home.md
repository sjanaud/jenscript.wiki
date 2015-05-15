##JenScript

JenScript is a JavaScript SVG Chart library

## How to create JenScript Chart?

```javascript
var view = new JenScript.View({
		name : 'container',
		width : 300,
		height : 200,
		holders : 20,
	});
	
	var bg1 = new JenScript.GradientViewBackground();
	view.addViewBackground(bg1);
	var textureBackground = new JenScript.TexturedViewBackground({
		opacity : 0.3,
		texture : JenScript.Texture.getTriangleCarbonFiber(),
		strokeColor : 'cyan',
		strokeWidth : 2,
		cornerRadius : 0
	});
	view.addViewBackground(textureBackground);

	var gloss = new JenScript.GlossViewForeground();
	view.addViewForeground(gloss);

	var proj = new JenScript.LinearProjection({
		name : "proj",
		paintMode : 'ACTIVE',
		minX : -1000,
		maxX : 1000,
		minY : -1000,
		maxY : 1000
	});
	view.registerProjection(proj);

	var outline = new JenScript.DeviceOutlinePlugin({
		color : JenScript.RosePalette.AEGEANBLUE
	});

	proj.registerPlugin(outline);
```

## Catalog

Online website [Catalog] (https://www.jensoftapi.com/site/framework/jenscript)

or you can run catalog out of the box. 
   
    npm install http-server -g
    http-server
