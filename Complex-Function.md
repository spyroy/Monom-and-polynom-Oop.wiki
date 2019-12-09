![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTjWv15h1ubUao-uaDq5E2u5GWvrfjMhtG2VXCuCij5mAHZ5UPa&s)
***
Complex Function uses all former classes to create the wante function we want to draw.
complex function is represented by left function, operator and right function,
the operations are:
* Plus, will add function right with function left.
* Times, will multiply the functions.
* Divid, will divide the functions.
* Max, will return the maximum value of greater function.
* Min, will return the minimal value of greater function.
* Comp, will compose the right function with the left one.
* None, if no operation was given.
* Error, for exeptions.

there are four ways to create Complex Function:
* with given function, can be Monom, Polynom or Complex Function.
* with given left function, operator and right function, such as - (Monom m , operation.plus, Polynom p ).
* with given left function, string operator and right function, such as - (Monom m , "mul", Polynom p ).
* with given string such as - "plus(mul(divid((x^5,x^3),plus(x,1)),min(x,5)),times(5x^4,7)).

when given the empty complex function thc class will return the empty polynom (aka 0);

for more information about composing functions: https://en.wikipedia.org/wiki/Function_composition