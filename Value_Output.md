### `Value_Output`:

Corresponds to:
[`Fl_Value_Output`](http://www.fltk.org/doc-1.3/classFl__Value__Output.html)

Inherits from:
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Value_Output( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Value_Output{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Valuator`](Valuator) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.soft ==> bool draggable` get
    > allowed to drag value outside range  
    > `obj.soft = bool draggable` set
*   `obj.textfont ==> str index` get ( [Fl_Font](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a2ac46d9f082834b969fffe490a03a709) index )
*   `obj.textfont = int|str font` set ( [Fl_Font](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a2ac46d9f082834b969fffe490a03a709) index or name )
*   `obj.textsize ==> int size` get ( in pixels )
*   `obj.textsize = int size` set ( in pixels )
*   `obj.textcolor ==> userdata color` get ( [Fl_color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.textcolor = int|userdata color` set ( [Fl_color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.value_size ==> int bytes` get ( corresponds to `Fl_Input_::size()` )