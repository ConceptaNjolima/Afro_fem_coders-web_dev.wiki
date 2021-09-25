In the previous weeks, we have built websites that do not have any styling to them. Some images were bigger than we wanted them to be, we wanted to make some text bold, or right-aligned, or center-justified, and others

To style HTML documents, we will use a language called Cascading Style Sheets(CSS)

To get started, we will explore what is known as inline styling. 
In-line styling is when we add our CSS to the HTML tags.

For example:
``` html
<h1 style=”color:red”>Welcome to our website</h1> 
```
creates a heading with a red color. 

Let’s break down the addition in the opening tag.
- style is an HTML attribute that lets HTML know that we are adding a style.
- Everything that is for styling the h1 tag is enclosed in quotation marks.
- CSS styles are declared as properties and values. In our example, the property is color and the value is read.


**Note: Multiple styles are separated by semicolons. **


For example:
``` html
<p style=”color:green;font-size:15px>This creates a paragraph with font color of green and font size 15 px</p>
```

What if we wanted to add styles to a combination of HTML tags?
Would we copy and paste that style to all the tags? That sounds tiring and boring already 🤔 

There are quick ways to do this.

**1. Div tags**
The div tag is a content division tag that enables collecting different HTML tags together for easy styling. The div tag has no effect on the content or layout of the page until it is styled.

**2. Section tags**
The section tag can be used to group content that is related and CSS styles can be applied to that group.

### Units in CSS

There are different ways of expressing a length in CSS.
The most commonly used ways are px(which stands for pixels) and %(percentage).

[Click here](https://www.w3schools.com/cssref/css_units.asp) to read more about Units in CSS 

[This video](https://youtu.be/GUeDgQF7AvM) has an excellent explanation of CSS units.

### CSS colors
In CSS colors can be explicitly named, say blue, or color values like RGB values can be used.
You never have to memorize these color values, you can always use a color picker to obtain the colors. 
An example of using color names, rgb and HEX values is:
``` html
<h1 style=”color:Tomato”>First heading</h1>
<p style="background-color:rgb(250, 20, 34);">First paragraph</p>
<h1 style="background-color:#ebe834;">Second Heading</h1>
```

There is a great description of color values in CSS [here](https://www.youtube.com/watch?v=JBRZ3KBfOk8)

A list of different color names can be accessed [here](https://www.w3schools.com/colors/colors_names.asp)


Major CSS styles
- Float
> Used for formatting and positioning the content
- Margin
> Creates space outside the borders
- Padding
> Creates space inside the borders
- Height/ Width
> Specifies the width and height of the element

### Resource:
1. [CSS in 20 minutes](https://www.youtube.com/watch?v=1PnVor36_40)