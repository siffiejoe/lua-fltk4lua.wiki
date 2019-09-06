### `Counter`:

Corresponds to:
[`Fl_Counter`](http://www.fltk.org/doc-1.3/classFl__Counter.html)

Inherits from:
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Counter( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Counter{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Valuator`](Valuator) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.step ==> int|double increment` get (normal step)
*   `obj.step = int|double increment` set (normal step)
*   `obj.lstep = int|double increment` set (large step)
*   `obj.textfont ==> str fontname` get
*   `obj.textfont = int|str font` set (index in font table, or name)
*   `obj.textsize ==> int size` get
*   `obj.textsize = int size` set
*   `obj.textcolor ==> userdata color` get ( [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.textcolor = int|userdata color` set ( [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.type ==> str mode` get (see below)
*   `obj.type = str mode` set (see below)

The `type` property / mode of counters can be set to one of the following
values:

*   `"FL_NORMAL_COUNTER"` (default)
*   `"FL_SIMPLE_COUNTER"`