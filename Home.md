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
 
`<head>`

`<title>Learning WebGL &mdash; lesson 1</title>`

`<meta http-equiv="content-type" content="text/html; charset=ISO-8859-1">`

`<script type="text/javascript" src="glMatrix-0.9.5.min.js"></script>`

and...

`<script id="shader-fs" type="x-shader/x-fragment">`

    `precision mediump float;`

    `void main(void) {`

        `gl_FragColor = vec4(1.0, 1.0, 1.0, 1.0);`

    `}`

`</script>`

Shader-fs and shader-vs actually not JavaScript but GLSL. Fragment shader does pretty much nothing, it has a bit of obligatory boilerplate code to tell graphics card how precise we want it to be floating-point numbers


##Adding a Shader##
1. This part of the code allows you to know your shader

`<script id="shader-vs" type="x-shader/x-vertex">`

    `attribute vec3 aVertexPosition;`

    `uniform mat4 uMVMatrix;`

    `uniform mat4 uPMatrix;`

    `void main(void) {`

        `gl_Position = uPMatrix * uMVMatrix * vec4(aVertexPosition, 1.0);`

    `}`

`</script>`

2. The function `<webGLStart>` holds details of objects, bkg color RGBa, ensure objects drawn behind bkg are hidden, and draws objects using buffers 

` function webGLStart() {`

        `var canvas = document.getElementById("lesson01-canvas");`

        `initGL(canvas);`

        `initShaders();`

        `initBuffers(); `

        `gl.clearColor(0.0, 0.0, 0.0, 1.0); `

        `gl.enable(gl.DEPTH_TEST); `

        `drawScene(); `

    `}`

3. Leave all of the WebGL setup code to a JavaScript function called webGLStart, which you can see is called once the page is loaded.

`   function webGLStart() {`

    `var canvas = document.getElementById("lesson01-canvas");`

    `initGL(canvas);`

    `initShaders();`

    `initBuffers();`

    `gl.clearColor(0.0, 0.0, 0.0, 1.0);`

    `gl.enable(gl.DEPTH_TEST);`

    `drawScene();`

  `}`


##Canvas##
1. This is where the 3D graphics live (new for HTML5) They support new kinds of JavaScript drawn elements in webpage -both 2D and 3D. Only specify layout properties here

`    </head> `

`<body onload="webGLStart();">`

    `<h1>Simple WebGL Drawings</h1><br />`

    `<canvas id="lesson01-canvas" style="border: none;" width="500" height="500"></canvas>`

    `<br/>`

#Starting the JS#
1. Implement commands 

`glMatrixArrayType = typeof Float32Array != "undefined" ? Float32Array : typeof WebGLFloatArray != "undefined" ? 

WebGLFloatArray : Array;`

`var vec3 = {};`

`vec3.create = function(a) {`

    `var b = new glMatrixArrayType(3);`

    `if (a) {`

        `b[0] = a[0];`

        `b[1] = a[1];`

        `b[2] = a[2]`

    `}`

    `return b`

##Vertices##
Define vertex postions as a JavaScript list. The triangle is at the center as (0,0,0).

`  var vertices = [`

         `0.0,  1.0,  0.0,`

        `-1.0, -1.0,  0.0,`

         `1.0, -1.0,  0.0`

    `];`

##getShader##
Creating either a fragment or a vertex shader based on its type and passing it as WebGL

`function getShader(gl, id) {`
      `var shaderScript = document.getElementById(id);`
      `if (!shaderScript) {`
          `return null;`
      `}`

      `var str = "";`
      `var k = shaderScript.firstChild;`
      `while (k) {`
          `if (k.nodeType == 3)`
              `str += k.textContent;`
          `k = k.nextSibling;`
      `}`

      `var shader;`
      `if (shaderScript.type == "x-shader/x-fragment") {`
          `shader = gl.createShader(gl.FRAGMENT_SHADER);`
      `} else if (shaderScript.type == "x-shader/x-vertex") {`
          `shader = gl.createShader(gl.VERTEX_SHADER);`
      `} else {`
          `return null;`
      `}`

      `gl.shaderSource(shader, str);`
      `gl.compileShader(shader);`

      `if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {`
          `alert(gl.getShaderInfoLog(shader));`
          `return null;`
      `}`

      `return shader;`
  `}`

##Matrix##
1. We send WebGL values from our JS style matrices

`  function setMatrixUniforms() {`

    `gl.uniformMatrix4fv(shaderProgram.pMatrixUniform, false, pMatrix);`

    `gl.uniformMatrix4fv(shaderProgram.mvMatrixUniform, false, mvMatrix);`

  `}`