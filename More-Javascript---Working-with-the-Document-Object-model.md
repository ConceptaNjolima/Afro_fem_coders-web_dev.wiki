Web browsers created Document objects when loading HTML. The Document objects are loaded as a tree of objects as the HTML elements get nested within each other.
You read more about the Document Object Model [here](https://www.w3schools.com/js/js_htmldom.asp)

Utilizing different parts of these objects, we can command HTML to act in different ways through our javascript code.
For example:
```html
<button onclick=”this.innerHTML=’Hello’”>Click me to say hello</button>
```
This code will create a button whose text will change to Hello when the button is  clicked.

> Do you see what causes the change?

Yes! The `onclick` is taking a javascript command to set the document’s inner HTML to ‘Hello’.

> Do you notice the use of single quotation marks inside the double quotation marks?

Alright!
Other cool things we can do are:
Accessing HTML elements 
The commonest way to access elements is by the html id.
For example:

```html
<html>
<body>

<p id="FirstParagraph"></p>

<script>
document.getElementById("FirstParagraph").innerHTML = "Hello World!";
</script>

</body>
</html>
```
In the script tag, we are using `document.getElementById` and then the name of the element’s id to change the innerHTML text

Check out this [resource](https://www.w3schools.com/js/js_htmldom_methods.asp) that explains more about `document.getElementById` and ‘.innerHTML`

 Working with HTML forms
We can use javascript to extract the information our users enter in HTML forms on our website.
Read this [great resource](https://developer.mozilla.org/en-US/docs/Learn/Forms/Your_first_form) that explains this well.

We will now go through last week’s design challenge.

Resources:
1. [Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
2. [Learn the DOcument Object Model in 18 minutes](https://youtu.be/y17RuWkWdn8)
3. [Javascript DOM crash course-35 minutes](https://www.youtube.com/watch?v=0ik6X4DJKCc)

