# Formatting Code
After much trial and error, these are the guidelines I tend to use when writing code. It's so much easier to correct something when the code isn't a mess.
## The Basics
* Use soft-tabs with a two space indent. It'll keep the same spacing, no matter what device you use.
* Lists should _always_ use the `<ul>`,`<ol>`, or `<dl>` tags.
* Try not to use closing tag comments, like `<!-- end of elemen-->`. It just slows loading time.
* Not all tags need to be closed, like the `<br>`,`<hr>`,`<img>`, and `<input>` tags.  

## The Great Debate: ids or classes?
If you're only using a certain element once on a page, use an `#id`. If not, use `.class`. If you're not quite sure, using `.class` is usually the safest route.  
* **Good** id candidates:  header, footer, modal popups, menus
* **Bad** id candidates: paragraphs, links, buttons, inputs  

Try not to use more than one id in a declaration

`#header .search #input-search {...}` should be avoided

## Who Cares About Caps?
Try your best to avoid using capitalization when it comes to tags. A few reasons using all lowercase (aside from content) is better is because:
* Mixing uppercase and lowercase names are bad
* Depending on the browser, case-sensitivity can cause errors in the site
* Lowercase just looks cleaner
* Lowercase is easier to write

## Quotes Are a Must
Please, please, please.. don't forget to quote your values. Cross-compatibility plays an important role here.  
* Don't do this: `<div class=element>`  
* Do do this: `<div class="element">`