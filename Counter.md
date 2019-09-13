### `Counter`:

Corresponds to:
[`Fl_Counter`](http://www.fltk.org/doc-1.3/classFl__Counter.html)

Inherits from:
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Counter( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Counter{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Valuator`](Valuator) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.step ==> int increment` get
    > `obj.step = int|double increment` set
    > ( normal step )
*   `obj.lstep = int increment` set
    > ( large step )
*   `obj.textfont ==> str fontname` get
    > `obj.textfont = int|str font` set  
    > ( index in [Fl_Font](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a2ac46d9f082834b969fffe490a03a709) table, or name )
*   `obj.textsize ==> int size` get
    > `obj.textsize = int size` set
*   `obj.textcolor ==> userdata color` get ( [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
    > `obj.textcolor = int|userdata color` set ( [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.type ==> str mode` get
    > `obj.type = str mode` set  
select mode:
    *   `"FL_NORMAL_COUNTER"` ( default )
    *   `"FL_SIMPLE_COUNTER"`