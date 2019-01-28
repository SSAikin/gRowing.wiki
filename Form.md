### Form
The form module has many functionalities inside him;

All code examples are based on that html, this html has the ideia of how the forms must be construct
```html
<div id="content" >
	<form action="hahah" method="get" id="form">
		<div class="form-row w-100">
			<div class="form-col">
				<label for="country" class="label required">Nome</label>
				<input type="text" placeholder="country" id="country" class="input" autocomplete="new-password">
				<!-- the autocomplete="new-password" is to avoid the chrome options -->
				<div class="error">

				</div>
			</div>
			<div class="form-col">
				<label for="select" class="label">Dono</label>
				<div class="select">
					<select name="">
						<option value="volvo">Volvo</option>
						<option value="saab">Saab</option>
						<option value="mercedes">Mercedes</option>
						<option value="audi">Audi</option>
					</select>
				</div>
				<div class="error">

				</div>
			</div>
		</div>
		<div class="w-100 form-row">
			<div class="form-col">
				<label for="telefone" class="label">Telefone</label>
				<input type="text" placeholder="telefone" id="telefone" class="input">
				<div class="error">

				</div>
			</div>
			<div class="form-col">
				<label for="email" class="label">Email</label>
				<input type="text" placeholder="email" id="email" data-cont="Ok" class="input prepend">
				<div class="error">

				</div>
			</div>
			<div class="form-col">
				<label for="inscreverse" class="label">Inscrever-se</label>
				<label class="switcher">
					<input type="checkbox" checked>
					<span class="slider round"></span>
				</label>
				<div class="error">

				</div>
			</div>
		</div>
		<button type="submit" name="button" class="btn btn-green">Submit</button>
	</form>
</div>
```
#### Validations
Make the front validation of the passed fields
###### validations will contain all the validations will be made, the avaiable types are:
- Presence
- MinLength
- MaxLength

The notify field identify an integration with another module, the Notfy :p

```js
const validation = new Validations({
	form: "#form",
	validations: [{
		validationType: "presence",
		fields: ["#name", "#telefone", "#email"]
	}],
	autoExecute: true,
	notify: true,
	notifyId: "#message"
})
```

#### AutoComplete
Allow to pass an array of values, and when a set field is typed, he will be auto fill (with options, obviusly);
Variables will contain the possibles options to the auto complete

```js
const autoComplete = new AutoComplete({
	target: "#country",
	variables: ["Brazil", "USA", "Japan", "England"],
	autoExecute: true
})
```

#### Select
Just to give you the ability to NOT call that, he will stylize all the selects
(yes, make an internal search in the select is in the plans)
```js
    const select = new Select();
```
##### FormFormat
A general class that can call all the functionalities, if you call him only whith autoExecute and scope, he will make the appends and prepends

#### JavaScript
```js
const form = new FormFormat({
	scope: "#content",
	autoExecute: true,
	validate: true,
	validation: {
		form: "#form",
		validations: [{
			validationType: "presence",
			fields: ["#name", "#telefone", "#email"]
		}],
		autoExecute: true,
		notify: true,
		notifyId: "#message"
	},
	autoComplete: true,
	autoCompleteVars: {
		target: "#country",
		variables: ["Brazil", "USA", "Japan", "England"],
		autoExecute: true
	},
	select: true
});
```