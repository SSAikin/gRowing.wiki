You can use it like:
```javascript
const notify = new Notify({
	type: "yellow", // we have green and red too
	message: "here you pass the message",
	autoExecute: true,
        position: "top" // You can use "top", "top-right", or "right-top" if you are super different, "bottom", and the list goes, that will positionate the notify
});
```
That code will create an float notification on some part of your screen