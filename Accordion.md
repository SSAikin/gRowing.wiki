### Accordion

#### Html
Here is an example of accordion:
```html
<div class="accord-container w-100" id="accordion">
	<div class="accord-group">
		<div class="accord-title first-accord close">
			Title-1
		</div>
		<div class="accord-text hide-accord formatted-text">
			Text-1
		</div>
	</div>
	<div class="accord-group">
		<div class="accord-title open">
			Title-2
		</div>
		<div class="accord-text">
			Text-2
		</div>
	</div>
	<div class="accord-group">
		<div class="accord-title last-accord close">
			Title-3
		</div>
		<div class="accord-text last-text hide-accord">
			Text-3
		</div>
	</div>
</div>
```
#### JavaScript
The accordion, in the moment, has this 3 parameter, target, autoExecute, and onlyOne
> target -> Indicates the mother class of the accordion

> onlyOne -> When one accordion open, the others will close
```js
const accordion = new Accordion({
	target: "#accordion",
	autoExecute: true,
	onlyOne: true
});
```