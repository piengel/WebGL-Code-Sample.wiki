![](http://logonoid.com/images/webgl-logo.png)
#Research Brief#

#What is WebGL#

- Web Graphics Library is a JavaScript based interactive API for 2D and 3D computer graphics. 
- It's an interactive 3D 2D computer graphics thats compatible within the web browser. It serves the purpose of allowing the user to naturally interact with the application.

##History of WebGL##
- The first WebGL came from Vladimir Vukicevic at Mozilla in 2006. He then proposed the API to the Khronos group later in 2009
- Today WebGL is mainly used for experimental interactive prototypes and games. It is still in its early stages, however, the potential is there, specially with the increasing hype of AR and VR.

##What Problems WebGL Solves##
- WebGL gives the ability for modern day browsers (Safari, Firefox, Chrome, etc.) to render highly intricate and interactive 3D/2D animations
- It does this by allowing GPU accelerated usage of physics, image processing, and effects as part of the web page canvas
- Elements can be mixed with other HTML elements and composited with other parts of the page or page background
- Anyone from gamers to educators. WebGL can also be used for AR and VR needs in markets such as buying a house, furniture shopping, or anything related to virtual tours.

#Getting Started#
The best way to set up your project is to get familiar with [Codepen](http://codepen.io/)

##Code Initialization##
1. Add a header for your HTML `<title>` and `<meta charset="UTF-8">`

2. Add the following code on `<body>` to your implementation.
 
`<script id="vertex-shader" type="x-shader/x-vertex">`

  `attribute vec4 vPosition; attribute vec4 vColor; varying vec4 fColor; void main() { gl_Position = vPosition; fColor = vColor; }`

`</script>`

and..

`<script id="fragment-shader" type="x-shader/x-fragment">`

  `precision mediump float; varying vec4 fColor; void main() { gl_FragColor = fColor; }`

`</script>`

##Adding a Canvas##
1. Add another `<body>` code thats `<div>`. This part of the code allows yout to control the sizing of the painting canvas. You can adjust it to whatever size you wan. We set it to the width of laptop we were using.

`<body>`

  `<div>`

    `<canvas id="gl-canvas" width="1400" height="512 ">`

    `</canvas>`

  `</div>`

2. To create a color selection menu add another '<div>', This code sample provides a description of each paint color that is provided and gives you the option to choose whatever color you want to. `<button>` allows you to clear your canvas

  `<select id="mymenu" size="7">`

      `<option value="0 ">Black</option>`

      `<option value="1 ">Red</option>`

      `<option value="2 ">Yellow</option>`

      `<option value="3 ">Green</option>`

      `<option value="4 ">Blue</option>`

      `<option value="5 ">Magenta</option>`

      `<option value="6 ">Cyan</option>`

    `</select>`

`<button id="clearButton">Clear</button>`

and then end it with `</div>` and `</body>`

##Copyright##
1. Adding the source code is one of the most important aspect towards this sample code:

    `</html>`

    `<script src='http://www.cs.unm.edu/~angel/COURSERA/CODE/Common/webgl-utils.js'>`

    `</script>`

    `<script src='http://www.cs.unm.edu/~angel/COURSERA/CODE/Common/initShaders.js'>`

    `</script>`

    `<script src='http://www.cs.unm.edu/~angel/COURSERA/CODE/Common/MV.js'>`

    `</script>`

    `<script src="js/index.js"></script>`

    `</body>`

    `</html>`

#Starting the JS#
1. Implement commands 

`"use strict";`

`var canvas;`
`var gl;`

`var maxNumVertices = 20000;`
`var index = 0;`

`var delay = 50;`

`var cindex = 0;`

`var colors = [`

##Creating your color palette##
To provide a color choice, simply call the command that you already created `var colors` and then create your values:

  `vec4(0.0, 0.0, 0.0, 1.0), // black`

  `vec4(1.0, 0.0, 0.0, 1.0), // red`

  `vec4(1.0, 1.0, 0.0, 1.0), // yellow`

  `vec4(0.0, 1.0, 0.0, 1.0), // green`

  `vec4(0.0, 0.0, 1.0, 1.0), // blue`

  `vec4(1.0, 0.0, 1.0, 1.0), // magenta`

  `vec4(0.0, 1.0, 1.0, 1.0) // cyan`

`]; // color choices`

##Brush Size##
For the user to interact with the choice selections, there must be a command that activates the menu option. 

`var m = document.getElementById("mymenu");`

This command will control the menu

`  m.addEventListener("click", function() {`

    `cindex = m.selectedIndex;`

  `});`

To create the clear button, call `var c` as the command that will create the clear button

`  var c = document.getElementById("clearButton")`

  `c.addEventListener("click", function(){`

    `index = 0;`

    `numPolygons = 0;`

    `numIndices = [];`

    `numIndices[0] = 0;`

    `start = [0];`

  `});`

#Touch Interactive##
The value touch on the canvas informs how far the mouse pointer can draw. This is called for mousedown, mouseup, and mousemove. 

`canvas.addEventListener("mousedown", function(event){`

    `mouseClicked = true;`

    `numPolygons++;`

    `numIndices[numPolygons] = 0;`

    `start[numPolygons] = index;`

  `});`
  
  `canvas.addEventListener("mouseup", function(event){`

    `mouseClicked = false;`

  `});`
  
  `canvas.addEventListener("mousemove", function(event) {`

    `if(mouseClicked){`

      `t = vec2(2 * event.clientX / canvas.width - 1,`

        `2 * (canvas.height - event.clientY) / canvas.height - 1);`

      `gl.bindBuffer(gl.ARRAY_BUFFER, bufferId);`

      `gl.bufferSubData(gl.ARRAY_BUFFER, 8 * index, flatten(t));`

      `t = vec4(colors[cindex]);`

      `gl.bindBuffer(gl.ARRAY_BUFFER, cBufferId);`

      `gl.bufferSubData(gl.ARRAY_BUFFER, 16 * index, flatten(t));`

      `numIndices[numPolygons]++;`

      `index++;`

    `}`

  `});`

  `gl.viewport(0, 0, canvas.width, canvas.height);`

  `gl.clearColor(0.8, 0.8, 0.8, 1.0);`

  `gl.clear(gl.COLOR_BUFFER_BIT);`

  `//`

  `//  Load shaders and initialize attribute buffers`

  `//`

  `var program = initShaders(gl, "vertex-shader", "fragment-shader");`

  `gl.useProgram(program);`

  `var bufferId = gl.createBuffer();`

  `gl.bindBuffer(gl.ARRAY_BUFFER, bufferId);`

  `gl.bufferData(gl.ARRAY_BUFFER, 8 * maxNumVertices, gl.STATIC_DRAW);`

  `var vPos = gl.getAttribLocation(program, "vPosition");`

  `gl.vertexAttribPointer(vPos, 2, gl.FLOAT, false, 0, 0);`

  `gl.enableVertexAttribArray(vPos);`

  `var cBufferId = gl.createBuffer();`

  `gl.bindBuffer(gl.ARRAY_BUFFER, cBufferId);`

  `gl.bufferData(gl.ARRAY_BUFFER, 16 * maxNumVertices, gl.STATIC_DRAW);`

  `var vColor = gl.getAttribLocation(program, "vColor");`

  `gl.vertexAttribPointer(vColor, 4, gl.FLOAT, false, 0, 0);`

  `gl.enableVertexAttribArray(vColor);`

  `render();`

`}`

`function render() {`

  `gl.clear(gl.COLOR_BUFFER_BIT);`

  `for (var i = 0; i <= numPolygons; i++) {`

    `gl.drawArrays(gl.LINE_STRIP, start[i], numIndices[i]);`

  `}`

  `setTimeout(`

    `function() {`

      `requestAnimFrame(render);`

    `}, delay`

  `);`

`}`

[Link](http://codepen.io/piengel/pen/LNQmgL) to WebGL Code Sample 