Ok, i made it simplest as possible, so, look that;
Basically you will make an HTML like:
```html
<div class="w-100" id="slideshow">
	<img src="css/slide_show/img1.jpg" alt="">
	<img src="css/slide_show/img2.jpg" alt="">
	<img src="css/slide_show/img3.jpg" alt="">
</div>
```
And thats it, simple right?
then you make a JS like:
```javascript
const slideshow = new SlideShow({
	mode: "slideShowGallery",
	target: "slideshow"
});
```
target is an ID;
we have 2 modes: slideShowGallery, and slideShow(default), test them