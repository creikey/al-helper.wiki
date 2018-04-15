The Vector class is a standard 2D vector class used for a number of things, like
 - display size
 - character position in 2d space
 - delta for the mouse movement

It overloads the following operators:
`+` with `Vector`

`*` with `Vector`

`*` with `template` scalar

`-` with `Vector`

`/` with `Vector`

`>` with `Vector`

`<` with `Vector`

The greater than comparators are mainly so that you can do code like this:

```C++
if(mousePos > upperLeftCorner && mousePos < lowerRightCorner) {
  std::cout << "Mouse inside box!" << std::endl;
}
```
![](https://i.imgur.com/2flRzSe.png)