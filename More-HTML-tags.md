In this section we will continue to learn more ways of displaying  information on a website using HTML tags.

### 1. HyperLinks

To add hyperlinks to your website, you use the `<a>` tag. We add an href attribute to the <a> tag which specifies the path the hyperlink should navigate to when clicked.
This path could be a link to an online website e.g google.com or a path to a locally stored file.
Examples:
Creating a hyperlink to an online website
```html
	<a href=”www.yahoo.com”>My Yahoo</a>
```

This line of code will create a hyperlink to yahoo.com. 

What text will show up on my website though?
My Yahoo or www.yahoo.com?

### 2. Buttons

Another common feature on websites is clickable buttons. 

Clickable buttons in html are defined using the `<button>` tag
The code for  creating  a clickable button with the text Submit  is:
```html
<button>Submit </button>

```

Since the customer uses buttons to interact with the backend, we will learn more about buttons, especially the different button attributes when we talk about making websites dynamic.

Read more about buttons [here](https://www.w3schools.com/tags/tag_button.asp)
 
### 3. Tables 

Some  information is best arranged in a table. So, to create tables in HTML, we will use the <table> tag.
To understand some components of tables, we will consider a table of a restaurant menu below


| Item | Cost|
|------|-----|
|Rice|3000|
Beef stew|5000
Juice|3000


The table above has rows and columns. How many rows and columns are there?
In the first row we have the titles “Item” and “Cost.
Then in the second row we have “Rice” and “3000”
What is in the third row? 🤔 

On the other hand, in the first column we have “Item”, “Rice”, “Beef Stew”, and “Juice”
What is in the second column?

Alright! 
So, how do we create a similar table in html?
We will use the table tag. But as noticed in the table above, we need a way to let html know the exact order of the different items in the table. 

To specify order, we will use the `<tr>` tag which stands for table row, the `<th>` tag which stands for table head, the `<td>` tag which stands for table data.

So the html for creating the table above would look like:

```html
<table>
<!-- To create the table-->
  <tr>
  <!-- To create the first row which has the column titles -->
    <th>Item</th>
    <th>Cost</th> 
  </tr>
  <tr>
<!-- To create the second table row -->
    <td>Rice</td>
    <td>3000</td>
  </tr>
  
  <tr>
<!-- The third table row -->
    <td>Beef Stew</td>
    <td>5000</td>
  </tr>
  <tr>
<!--The fourth table row -->
    <td>Juice</td>
    <td>3000</td>
  </tr>
<!-- Closing the table tag -->
</table>
```
Hmm! That was a lot!
Please do not hesitate to ask any questions you have. 
 


### 4. Forms

Another important HTML tag that is commonly used is the forms tag.
Forms are used to collect user input. For example, everytime you  login in to a website, you are using some version of html forms.

How do we implement forms?

You guessed it!
We use the `<form>` tag 👏 
	
Consider the form below

![Login form](https://github.com/ConceptaNjolima/Afro-Fem-coders-Mobile-Web-Dev/blob/master/LoginPhoto.png)


From this form, we see that:

- The form has a heading which is an h1 with text “AfroFem Coders Login”
- Then, there is a label “Firstname” before the first input field. This label is intended to guide the user on what to put in the first input field.
- The same pattern is used for the Password. There is a label to let the user know that we need a password, and then an input field after.

**Therefore, the major parts of a form are the labels and the input fields.**

In the `<form>` html tag, we will specify the label using the `<label>` tag and the input field using the `<input>` field.

I created the above form using the code below
```html
<form type="submit">
  <label for="fname">First name:</label><br>
  <input type="text" name="fname" value="John"><br>
  <label for="lname">Password:</label><br>
  <input type="text" name="lname" value="Doe">
</form>
```
**Note:** The `<br>` tag is a break tag that will create a break between the input and the label.

Can you identify the opening and closing form, input and label tags?

These tags take different attributes to specify what you want the label, input, or form to do. 
What attributes are used in the form above? 🤔 
	
### Other html tags

There are so many other html tags used to do different things, but the html tags we have so far covered are the fundamental tags in commonly used  in website.
Is there an element you have seen on a website before, and are curious to know how it is implemented? Let’s talk about it, and we might find an html tag for that element :)

## **Bonus!**
We all love bonuses. Why not a bonus html tag? 😄 

### Comment tag
Comments are a way programmers add notes to their code. The comments are written in a way that the computer will not execute any thing in that format. However, these comments are very important when another person is reading your code, or you are reading your own code after a long time.

So, in html, you can add comments using the `<!--The comment text is here -->`. So `<!--` is the opening tag and `-->` is the closing tag.
Actually VS Code _(VS Code? What's that? That's a short form of Visual Studio code..Ahaaa, Learned it?)_ provides a shortcut. If you highlight text that you want to comment out and press `Ctrl+/`, the opening and closing tags are added for you! _Magic!!_

What a Bonus!! 🎉 

## More Resources
**Install Live HTML Preview plugin in Visual Studio Code to view your HTML changes in real-time. This is the plugin I installed during the lecture session.**
1. [Tables](https://www.youtube.com/watch?v=Zt-mC2Vfeek&ab_channel=PixemWeb)
2. [Forms](https://www.youtube.com/watch?v=D4jj3HHrnSU)

