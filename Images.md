### Images
The most part of the images are made to be used with grid, but you can use your own sizing method :p

Well, we have basically 4 classes image-round, image-crop, image-icon and change-image
Yes, you can use them together
```html
<div class="image-round sqr-30 change-image">
	<img src="css/slide_show/img1.jpg" alt="">
	<div class="change-content">
		<div class="change-text">
			Change Image
		</div>
	</div>
</div>
```
The ideia here is an round image, 30x30, when hover has an overlay indicating that can be changed;
image-icon is used to be clicked, one use is
```javascript
$(".image-icon").on('click', function(){
	$(this).modal({image: true});
});
```
or
```javascript
document.getElementById("my-image-icon").addEventListener("click", function() {
	const image = new Modal({
		image: true,
		content: this
	});
});
```