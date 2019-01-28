I realy like that part, is a ready to use sidebar ok?
is really nice, and customizable, by 2 ways;
First: you build the HTML so you choose;
Second: Re-writen the classes;
to use is simple, the JS is:
```javascript
const sidebar = new SideBar({
	autoExecute: true
})
```
and the HTML i use is
```html
<div id="mySidenav" class="sidenav">
	<a class="item-nav" href="#">About</a>
	<a class="item-nav" href="#">Services</a>
	<a class="item-nav" href="#">Clients</a>
	<div class="drop-down-group">
		<a class="item-nav drop-down">Dropdown
			<i class="ico-down ico-down-style"></i>
		</a>
		<ul class="drop-down-content">
			<li class="item-nav drop-item" href="#">About   </li>
			<li class="item-nav drop-item" href="#">Services</li>
			<li class="item-nav drop-item" href="#">Clients </li>
			<li class="item-nav drop-item" href="#">Clients </li>
		</ul>
	</div>
</div>
<div class="for-hover-side" id="side-bar-open">
	<button type="button" name="button" class="button-open-sidebar hide-button">
		<span id="side-button" class="ico-right hide"></span>
	</button>
</div>
```
The button is because you can open and close the sidebar