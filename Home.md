Hacker Slides allows the creation of HTML5 presentations using the reveal.js framework.
It has a built-in markdown editor (using github flavoured markdown) and a preview.

## Changing Backgrounds
To access the features of reveal.js to customise the look and transition of slides, we can insert commands using the following example syntax (which will add a background image to a slide):

```html5
<!-- .slide: data-background="image_url" -->
```
### colours

```html5
<!-- .slide: data-background="#dddddd" -->
```

### images

```html5
<!-- .slide: data-background="image_url" -->
```

### tiled

```html5
<!-- .slide: data-background="image.png" data-background-repeat="repeat" data-background-size="100px" -->
```

### video background

```html5
<!-- .slide: data-background-video="video.mp4,video.webm" -->
```
can use animgifs too

### iframes
```html5
<!-- .slide: data-background-iframe="https://yourserver.com/coolpage" -->
```

## Transitions

You can use different transitions for text versus background

eg: 
```html5
<!-- .slide: data-background="#2d9e3a" data-transition="slide"  data-background-transition="zoom"-->
```
choice of transitions:
- none
- fade
- slide
- convex
- concave
- zoom


## Fragments

Place this after the element that should come up incrementally (a fragment)
```html5
<!-- .element: class="fragment" data-fragment-index="2"-->
```
notice that you can change order there too by using the index

## Tips on using Markdown

## Known Bugs
- many of the transitions and background effects don't render in the preview.
you may need to open the presentation and refresh to see the effects.

