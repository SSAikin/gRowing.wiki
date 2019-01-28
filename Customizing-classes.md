Ok, so you want change my style? my swag? ok :D
I can't put the hole list of classes, because is, well, to much, but the ideia is simple, the files are pure css, and are separated by type, "sidebar", "table", that kind of things, with the examples, and reading, i know you can do it, i hope my example page help you, just require my css before yours, and you me fine, use the same names, and all will work fine, aways get utils, and mains, i will show an example, of the autocomplete, because i dont touch that part in the page of autocomplete, so here we go:
This is the class of the itens of autocomplete:
```css
.autocomplete-items {
    padding: 10px;
    cursor: pointer;
    background-color: var(--white);
    border-bottom: 1px solid var(--grey);
    z-index: 9999999;
}
```
you can change-it for something like:
```css
.autocomplete-items {
    background-color: #719ECE;/* blue*/
    border-bottom: 1px solid #fff;/* White */
}
```
And that should do the job, extend, change, make greater, make good use, and good luck!