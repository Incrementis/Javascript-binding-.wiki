# Welcome to the Javascript-binding- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-save-arguments-into-a-variable-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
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
 :closed_book: After using _**bind**_ in the listing above, one could think that the bound method _**Filled**_ should be callable by e.g. `emptyContext.Filled();` or `emptyContext["Filled"];`, but it seems this not the case.

The method _**bind**_ could find its usefulness in [Higher-order-functions](https://github.com/Incrementis/Javascript-higher-order-functions-/wiki) like the Javascript method [_**forEach**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach). 

An array of listings shall now follow:

1.Listing - 


STILL IN WORK!!