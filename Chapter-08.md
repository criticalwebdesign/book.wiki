
Links, references, and footnotes from Chapter 8 - Generative Design




## Context - Generative Design

In Chapter 8 we explore generative design, looking at the loop as a computational construct that evades the human condition. That is, the loop allows a viewer a never-ending and no-way-out experience. Works by Amy Alexander, Allison Parrish, and Lauren Lee McCarthy  influence exercises in the modules as readers create a playful “Geneartive Arp” website, riffing on a series of paintings by DADA artist Jean Arp.





## Module 8.1 Generative Arp Visualization




## Module 8.2 SVGs & Color Arrays

## Module 8.3 








![xxxxx](images/08)




## Generative Art and Design

More inspiring examples of generative design

- A browser extension that shows curated generative works when you open a new tab https://arttab.xyz/ 
- A selection of generative projects https://www.artblocks.io/ 
- Generative Design: Visualize, Program, and Create with JavaScript in p5.js, 2nd Edition (2018) https://generative-gestaltung.de
- Form+Code in Design, Art, and Architecture (2010) https://formandcode.com 
- Generative design tutorials and examples https://generativeartistry.com/ 
- Google Experiments https://experiments.withgoogle.com/ 
- https://www.rightclicksave.com/article/an-interview-with-frieder-nake


## Creative Coding Tools

- https://p5js.org/
- https://svgjs.dev
- Two.js https://two.js.org (Jonathan "Jono" Brandel) is a two-dimensional drawing library for the web that also lets you output graphics to the page using SVG, HTML Canvas, and WebGL. See his [codepen](https://codepen.io/jonobr1/) for [inspiring examples](https://codepen.io/jonobr1/pen/MWaeWRr) [created using two.js](https://codepen.io/jonobr1/pen/qBONdKX)
- http://paperjs.org/
- Three.js https://threejs.org (Ricardo Cabello) is a 3D graphics library for the web using JS and WebGL. This framework, and Cabello's (“mrdoob”) personal work, is rooted in the early generative visualizations of the DemoScene and Flash. See his [work](https://mrdoob.com/#/117/fire) at https://mrdoob.com
- https://d3js.org/
- https://twinery.org/


## Flash

Macromedia’s Flash was a software tool that combined an animation timeline, a highly intuitive vector drawing and tweening tool, and a script editor which allowed creators to attach scripts to keyframes, objects, or events. Flash files could be exported in SWF format and then embedded in HTML. Flash was widespread, inspiring international conferences, and artists, designers, game developers across the web. Adobe, who purchased Macromedia, has mostly discontinued Flash today due to performance, accessibility, and security issues on mobile devices. While publishing Flash projects online is no longer possible one can still find evidence of its impact on generative design:

- Flash Math Creativity (see photos http://levitated.net/bones/flashmath/photos.html) with interviews and sample code from generative artists and designers 
- Jared Tarbell https://www.artnome.com/news/2020/8/24/interview-with-generative-artist-jared-tarbell 
- Paul Prudence https://www.transphormetic.com/ 
- Manny Tan https://experiments.withgoogle.com/search?q=Manny%20Tan 
- The New York Times has recently made it possible to view all their interactive reporting built using Flash in their archives. See: Robert Kosara, “The New York Times Now Has a Web Flash Player,” (January 8, 2024) https://eagereyes.org/blog/2024/nytimes-web-flash-player.



## Electronic and Generative Literature

Examples related to computational, electronic, or generative literature/poetry

- The Electronic Literature Archives https://eliterature.org/electronic-literature-archives/
- The Electronic Literature Organization https://eliterature.org/
- The New Media Writing Prize https://newmediawritingprize.co.uk/
- The New River: A Journal of Digital Art & Literature https://thenewriver.us/
- The School for Poetic Computation https://sfpc.study/
- Taper https://taper.badquar.to/



## Generative Design in Games

Related examples found in video games

- https://gigl.scs.carleton.ca/sites/default/files/ling_xu/treemodelingwithguidingvectors.pdf
- https://www.google.com/search?q=procedural+generation&tbm=isch
- https://taper.badquar.to/2/tty.html
- https://en.wikipedia.org/wiki/Development_of_No_Man%27s_Sky
- https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life
- https://en.wikipedia.org/wiki/Boids


## Demoscene

Another important influence on the history and practice of generative art is the demoscene, a subculture of hackers, clubs, and competitions (a.k.a. demoparties) (Figure 8.x) that blended creativity, hacking, and hardware testing. Emerging in Europe during the 1980s, demos were small self-contained computer programs written to test computer hardware capabilities using the most intense algorithmically-generated graphics and audio effects of the time. Typical competition categories restricted the size of the demo's executable, the compiled code packaged into a single file, by overall size (e.g. 1k, 4k, or 64k), and platform (8-bit like Atari or Commodore 64 or 16 bit Amiga). While the results (like "[PC DOS Demoscene mix](https://www.youtube.com/watch?v=O4T7pIs--LA)" or "[Hologon by The Electronic Knights [Amiga 500]](https://www.youtube.com/watch?v=pYtleuGV7ok)") might appear simplistic today, their output can be appreciated for their technical and artistic constraints when considering the abundant limitations on their hardware and access to programming resources (Stinson, Liz. “[The Ever-Changing Art of the Screensaver.](https://eyeondesign.aiga.org/the-ever-changing-art-of-the-screensaver/)” in Eye on Design).  

<a href="https://upload.wikimedia.org/wikipedia/commons/e/ea/Assembly2004-areena01.jpg" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/e/ea/Assembly2004-areena01.jpg" width="600"></a>

Caption: Hackers gathered in an ice rink during the 2004 Assembly demoscene party in Finland



## Generative Interfaces

Example generative art and design web interfaces

- The NSynth Sound Maker (2017) by Yotam Mann https://experiments.withgoogle.com/sound-maker
- Pixeldudesmaker by 0x72 https://0x72.itch.io/pixeldudesmaker
- itch.io is popular for publishing indie games, but also showcases an impressive collection of procedural generators https://itch.io/tools/tag-procedural 
- Pippen Barr https://pippinbarr.com/itisasifyouweredoingwork/
- https://galaxykate0.tumblr.com/post/139774965871/so-you-want-to-build-a-generator



## P5.js

- https://p5js.org/
- https://www.w3schools.com/graphics/canvas_intro.asp



## P5 Intro

<!-- Formerly: 
Exercise 8.3.1 Create Generative Arp with p5.js -->

In this introduction to p5.js you’ll recreate a basic version of Generative Arp. As with other libraries, you can use p5.js by downloading or hotlinking to the Javascript file on a CDN. To minimize setup, we use the p5.js editor in the browser.

1. Open the p5.js Web Editor https://editor.p5js.org which will show a new file (a “Sketch”) where you can immediately start coding.

> **Author’s Note: P5 Editor** <br>
> Like other code playgrounds, you can sign up and log into the p5.js editor so that you can save your sketches in a personal library. 

2. p5.js contains two default functions in the main Sketch file. The `setup()` function is called once, when the program starts, to define key properties of the coded environment (like background size and color). The `draw()` function runs directly after, continuously executing the lines of code contained inside its block until the program is stopped. Update your `draw()` function to match ours below and press the play button at the top left corner in the web editor interface. You should see a line that extends diagonally from the top left corner `(0,0)` towards the middle of the canvas `(100,100)` (Figure 8.32).

```p5
function draw() {
	background(220);
	line(0,0,100,100);
}
```


![xxxxx](images/08)


![xxxxx](images/08)


![xxxxx](images/08)


![xxxxx](images/08)
















## SVG

- https://www.w3schools.com/colors/default.asp
- https://www.w3schools.com/graphics/svg_intro.asp



## Resources

- [HTML & CSS](Resources#html-css)
- [Javascript](Resources#javascript)

