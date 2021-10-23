### Creating .js files
In the previous weeks, we have been adding our javascript code in the ```<script></script>``` tag. However, as the javascript code increases in complexity and length, it is not easy to read Html with javascript.

To keep our Html code clean, we will create a new file with .js extension and then link that file in the Html.
To link the javascript file, we will use:
```js
<script src="move.js">
```

We will use the script tag to create the link to the Javascript file.
In the script tag, we will add a ```src``` attribute that will be the name of the source file or the .js file we created.


_Note: Unlike CSS whose link is added in head of the Html document, Javascript’s link is added at the end of the body of the Html file_

Summary Html document layout with CSS and js files

``` html
<!DOCTYPE html>

<html>
<head>
  <link rel=”stylesheet” src=”styles.css”></link>
</head>
<body>

<h1>All the html tags are before the scripts tag</h1>

<script src="move.js"></script>

</body>
</html>

```

### Conditionals

When writing code, we sometimes want to specify the conditions under which certain code is executed. In Javascript, these conditions are specified using if, else if, and else statements.

For example: According to the Ugandan law, all persons above the age of 18 years are not allowed to buy alcohol. Then we can write Javascript code to allow or deny someone from buying alcohol.

```js
if (age>=18){
  console.log(“You can buy alcohol. Do not drink and drive”);
}
else{
  console.log(“Alcohol is not for sell for people under the age of 18. Sorry!“);
}
```

Read more about conditional statement [here](https://www.w3schools.com/js/js_if_else.asp)

### Functions

We have written so much Javascript code! Unbelievable!

However, we need to further organize our code so that it is a lot easier to read.
We will use functions to bundle up our code into related chunks, and we can call the function whenever we want to execute a certain task.
To define a function:

```js
function myFunction(){
 //Write all code here
};

myFunction()
```

The above function definition has:
1. function: This is a keyword used to tell Javascript that we are defining a function
myFunction is the functions name, you can name this anything
2. () These parentheses are where we will be putting our function’s arguments. Arguments are what the function requires to perform its tasks.
3. Then all the code is enclosed in braces or {} and the function is ended with ;
4. Lastly, we have the function call, which is the way you tell Javascript to execute the code that is in the defined function.

### Some useful resources
- [This document](https://www.w3schools.com/js/js_functions.asp) has great information about functions.

- A good explanation of how functions work is [here](https://www.youtube.com/watch?v=Tvu1FqhOUrQ)


### Bonus

Getting user input
To get input from a user in Javascript, we can use the ```prompt``` function as shown below.
```js
var name = prompt("Please enter your name", "No name entered");
```