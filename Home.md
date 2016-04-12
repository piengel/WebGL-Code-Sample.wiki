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

###Code Initialization###
1. Add a header for your HTML `<title>` and `<meta charset="UTF-8">`

2. Add the following code on `<body>` to your implementation.
 
`<script id="vertex-shader" type="x-shader/x-vertex">`

  `attribute vec4 vPosition; attribute vec4 vColor; varying vec4 fColor; void main() { gl_Position = vPosition; fColor = vColor; }`

`</script>`

and..

`<script id="fragment-shader" type="x-shader/x-fragment">`

  `precision mediump float; varying vec4 fColor; void main() { gl_FragColor = fColor; }`

`</script>`

3. Add another '<body>' code thats '<div>'. This part of the code allows yout to control the sizing of the painting canvas. You can adjust it to whatever size you wan. We set it to the width of laptop we were using.

`<body>`

  `<div>`

    `<canvas id="gl-canvas" width="1400" height="512 ">`

    `</canvas>`

  `</div>`

4. To create a color selection menu add another '<div>', This code sample provides a description of each paint color that is provided and gives you the option to choose whatever color you want to. `<button>` allows you to clear your canvas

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

5. 


