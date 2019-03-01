# Welcome to the Javascript-binding- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-save-arguments-into-a-variable-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-bind-and-curry-/wiki)
***

The Javascript`s [_**bind**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method should allow a function to get a new [context](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/wiki). An example follows:

```javascript

var emptyContext=
{
	Message: "I am the empty Context"
};

function Filled()
{
	console.log(this);
}

//Outputs the content of the "Window" object
//"Window" is in this case the global context/global object
console.log(Filled());

var FilledContext = Filled.bind(emptyContext);

//Outputs the content of the "emptyContext" object
console.log(FilledContext());

//Outputs the content of the "emptyContext" object
console.log(emptyContext);

``` 
 :closed_book: After using _**bind**_ in the listing above, one could think that the bound method _**Filled**_ should be callable by e.g. `emptyContext.Filled();` or `emptyContext["Filled"];`, but it seems this is not the case.

The method _**bind**_ could find its usefulness in [Higher-order-functions](https://github.com/Incrementis/Javascript-higher-order-functions-/wiki) like the Javascript method [_**forEach**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach). 

An array of listings shall now follow:

**Listing 1 - _**forEach**_ - providing an optional argument for a receiver**

***

```javascript
var List =
{
  Content: [],
  Insert: function(element)
  {
  	this.Content.push(element);
  }
}

var newContent = [22, 44, 55, 66, 111];

//1.Argument = callback function/method 
//2.Argument = receiver
newContent.forEach(List.Insert, List);

//All "newContent" elements are now found in the "List" object
console.log(List.Content);
``` 
Even though _**forEach**_ offers an optional receiver argument it is important to keep in mind that not all higher-order-functions do. A solution should be presented in the next listing.
***

**Listing 2 - _**forEach**_ - using a wrapper function to access receiver**

***

```javascript
var List =
{
  Content: [],
  Insert: function(element)
  {
  	this.Content.push(element);
  }
}

var newContent = [22, 44, 55, 66, 111];

//has a wrapper function as argument
newContent.forEach(function(element)
{
	List.Insert(element);
});

//All "newContent" elements are now found in the "List" object
console.log(List.Content);
``` 
This kind of approach in the second listing seems so common that it is supported by [ES5](http://www.ecma-international.org/ecma-262/5.1/) in the method _**bind**_ which its use should be shown in the last listing.
***

**Listing 3 - _**forEach**_ - using method _**bind**_ to avoid an own writen wrapper function**

***

```javascript
var List =
{
  Content: [],
  Insert: function(element)
  {
  	this.Content.push(element);
  }
}

var newContent = [22, 44, 55, 66, 111];

//Uses the "bind" method to define a receiver
newContent.forEach(List.Insert.bind(List));

//All "newContent" elements are now found in the "List" object
console.log(List.Content);
``` 
The _**List**_ object`s method _**Insert**_ is bound to the object _**List**_, but the receiver object does not have to be _**List**_.

***

## Content
The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-binding-/blob/master/wiki_images/Figure1.gif)


* Clicking on a puzzle field will activate a stamp with a number on that field

* 🅱️ utton "_GO_" checks if the stamps on the puzzle fields are set correctly

* 🅱️ utton "_RESET_" resets all made stamps, so the player could beginn from start

* When the puzzle fields are marked correctly the result will be shown in the web browser 


To use the project just download the files and execute "**index.html**". Note that all files(folders "**wiki_images**" and "**PaintNET**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

The "**PaintNet**" folder contains .pdn files which can be opened and altered with [PaintNET](https://paint-net.en.softonic.com/) for simple picture editing.