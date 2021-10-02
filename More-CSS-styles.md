Another week of CSS, Yeyyyy 👯 

![CSS style gif of a man trying to open a blind in so many ways, just like finding the right dimension in CSS](https://media0.giphy.com/media/13FrpeVH09Zrb2/200.webp?cid=ecf05e47idvemvjypohdk2nmf6z05a36x76lx5apt4vn1d21&rid=200.webp&ct=g)

Last week we added a style attribute to our HTML tags to add styles to our websites. But imagine how messy that quickly gets especially when you add so many styles!

This week, we will be separating our code for styling from our HTML code by using a separate file that we will call styles.css

To get started, we will create a new file in our project folder called styles.css

We will be adding all our styles in the styles.css and using the link tag, we will link the styles.css to our HTML file. 
This link is always added to the head tag of the HTML code. 
> Can you guess the reason we add it to the head tag? 🤔 

An example of a link connecting HTML to CSS is shown below:

``` html
<link rel=”stylesheet src=”styles.css”></link>

```
The ```rel``` attribute stands for **relationship** which defines the relationship between my current document and the linked document. 

In our case, the styles.css document is a stylesheet to the HTML document.
Then the src attribute defines the source where the link connects.

Okay! Now that we have our CSS file and HTML file connected, let us add styles!


## Adding Styles to CSS files

To add a style we will need two things: First, the specific HTML tag we are connecting to. Second, the style we are adding to that HTML tag
There are so many ways to select the specific HTML tag you want to style.
The commonest three we will look at are using universal, class, and id selectors

### Type selectors
This is when you use the HTML tag itself.

For example:
```css
h1{color:tomato; font-size:12px;}
```

Note: Type selectors are applied to all HTML tags of the type selected.
In our example, all h1 tags would have their color as tomato and their font-size as 12px
Read more about type selectors [here](https://developer.mozilla.org/en-US/docs/Web/CSS/Type_selectors)

### Class selectors
This is when we define a class in a given HTML tag, and use that class name in the CSS to add styles.

Consider the example below:

The html code
```html
<div class=”welcome” >
<h1>Your Home Apartments</h1>
<p>Welcome to your Home Apartments. Your home away from home. Offering the most affordable Apartment rentals around town</p>
</div>
```
The CSS code
```css
.welcome{padding: 50px}
```

From the example above, we create a div containing a heading and a paragraph. We added a class attribute to the opening tag of the div. And using the same class name, we are able to style all the elements in the div.
Note: We add a full stop or period symbol before the class name in CSS!
[here](https://developer.mozilla.org/en-US/docs/Web/CSS/Class_selectors)

What if I wanted to style only one element within the div, how do I do that? :thinking

### Id selectors
This is when we add an id attribute to the HTML tag we intend to style.
Consider the example below:

The html code
```html
<h3> id=”contact”>Contact Us<h3>
```

The CSS code
```css
#contact{color: green;}
```

In this example, we created an h3 in HTML and added an id, then used that id in CSS to add styles to that HTML tag.
Note: We add # before the id name in CSS!
Read more about id selectors [here](https://developer.mozilla.org/en-US/docs/Web/CSS/ID_selectors)

## Bonus!
### CSS Borders
When we worked with HTML tables, there was something we did not talk about: adding borders to our tables. All tables have borders to ease the separation of the different items and make columns and rows clear.
To add borders to our tables, we will use a CSS style called borders.
The border-style allows values for the border width, values, and border style.
For example:

``` css
table {
  border-width: 2px;
  border-style: solid;
  border-color: black;
}
```

This can also be summarized as:

```css
table {border:2px solid black;}
```

### Time for you to practice more CSS styles!!
![A woman saying Let's do it](https://media0.giphy.com/media/p6qWfRJ4RxltUEmrl9/200w.webp?cid=ecf05e47eekng2m5dhjbk7zxvwuqc7dms4n2odhgjvsn3htx&rid=200w.webp&ct=g)
