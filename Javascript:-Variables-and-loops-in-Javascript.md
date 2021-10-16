Last week, we looked at the different ways of telling a computer the type of data you are typing in, which we called data types. 
To start, we will look at how to store that data in a memory location. 
We will create variables that will be containers for the different data we want. 
For example:
```js
var myString=”This is our string”
```
Will create a container for the text “This is our string”. The name of the container is ```myString```
So if we run ```console.log(myString)```, we will have our string printed out.

## LOOPS

If you want a line of code to repeat itself for a certain number of times, then that code is said to be in a loop. 
Loops come in handy when you want to accomplish a repetitive task. For example; if I want to run a function with 40 lines of code 100 times, it is time consuming and not computer-like  to write the 40 lines of code 100 times! 

Utilize these resources to understand loops:
* [Looping code](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Looping_code)

* [For loops explained](https://www.youtube.com/watch?v=wxds6MAtUQ0)

Let’s get started

## For loop

The for loop is used to run code for a certain number of times
Syntax: 

```js
for(start;condition;counter){
/*Your code is written here*/
}
```
The `start` refers to the variable from which we can start, most times we start at 0

Then, `condition` is the condition within which the loop runs

`counter` refers to how the start gets changed as it gets closer to the stopping condition.

**Example**
The for loop below will console log 10 numbers:
```js 
for (let i=0;i<10;i=i+1){
	console.log(i)
} 
```
**Parts of the for loop:**
* The for keyword that tells Javascript that this a for loop
* The start is i=0
* The condition is for all values of i less than or equal to 10

## While loop
The while loop runs code while a certain condition holds true
Syntax:
```js
while(condition){
# do all this
}
```
**Parts of the while loop**
* The while keyword that tells Javascript that this is a while loop
* The condition which will let the while loop run for as long as it holds true
* Then the code enclosed in curly braces{}

Check this [video](https://www.youtube.com/watch?v=6fDBz8u1MkE) out to learn more about while loops

Another way to achieve loops is a do..while loop. You can find a detailed explanation on do..while loops [here](https://youtu.be/v9zgD8wjtbw)

### Additional resources:
1. [For loop explained](https://www.w3schools.com/js/js_loop_for.asp)
1. [while loop explained](https://www.w3schools.com/js/js_loop_while.asp)
1. [Breaking out of loops](https://www.youtube.com/watch?v=QSuTH0C_3_Y)

## Session review
Please give feedback on how the track is going using [this link](https://docs.google.com/forms/d/1BC2ul7zlJgi759F-rhni7eNwDyhDkj6j888WdEYC0UQ/edit)

