### `Value_Input`:

Corresponds to:
[`Fl_Value_Input`](http://www.fltk.org/doc-1.3/classFl__Value__Input.html)

Inherits from:
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Value_Input( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Value_Input{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Valuator`](Valuator) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.soft ==> bool draggable`
    >`obj.soft = bool draggable`  
    > allowed to drag value outside range
*   `obj.input userdata` get ( [Fl_Input](https://www.fltk.org/doc-1.3/classFl__Input.html) )
*   `obj.shortcut ==> userdata key` get  
    > ( 'key code', or 0 if last event was not a key )  
    > `obj.shortcut = int|str|userdata key` set  
    > see differences in [Lua-vs-Cpp](https://github.com/siffiejoe/lua-fltk4lua/wiki/Lua-vs-Cpp) for adding key combinations
*   `obj.textfont ==> str index` get ( [Fl_Font](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a2ac46d9f082834b969fffe490a03a709) index )
    > `obj.textfont = int|str font` set ( [Fl_Font](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a2ac46d9f082834b969fffe490a03a709) index or name )
*   `obj.textsize ==> int size` get ( in pixels )
    > `obj.textsize = int size` set ( in pixels )
*   `obj.textcolor ==> userdata color` get ( [Fl_color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
    > `obj.textcolor = int|userdata color` set ( [Fl_color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.cursor_color ==> userdata color` get ( [Fl_color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
    > `obj.cursor_color = int|userdata color` set ( [Fl_color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )