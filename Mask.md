
### Mask
Yeah boys, we have maks too :p

Well, the mask dont have any style, or css, only the js, so, i will skip the HTML with the classes you need, and focus on the js, is preety simple.

First of all, or classic autoExecute. The format is simple, but don't miss judge, he has to be like that, the "0" will be the character anything else, we will considerate part of the mask, and the target is in  what field that should be put
```js
const mask = new Mask({
	autoExecute: true,
	format: "(00) 0000-0000",
	target: "#telefone"
});
```
