### `Spinner`:

Corresponds to:
[`Fl_Spinner`](http://www.fltk.org/doc-1.3/classFl__Spinner.html)

Inherits from:
[`Widget`](Widget)

**Constructors**
*   `fl.Spinner( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Spinner{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:range( int min, int max )`
---
**Properties**
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.step ==> int val` get
*   `obj.step = int val` set
*   `obj.color ==> userdata color` get ( background [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.color = userdata color` set ( background [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.value ==> int val` get
*   `obj.value = int val` set
*   `obj.format ==> str val` [get](https://www.fltk.org/doc-1.3/classFl__Spinner.html#a25ee41559aa71f3c1e9d9431d2389348)
*   `obj.format = str val` [set](https://www.fltk.org/doc-1.3/classFl__Spinner.html#aa1e6cace6f88b672a7d8ba219bf0c248)
*   `obj.minimum ==> int min` get
*   `obj.minimum = int min` set
*   `obj.maximum ==> int max` get
*   `obj.maximum = int max` set
*   `obj.textfont ==> str style` get
*   `obj.textfont = str style` set
*   `obj.textfont = int index` set ( [Fl_Font](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a2ac46d9f082834b969fffe490a03a709) index in font table )
*   `obj.textsize ==> int pixels` get Fl_Fontsize
*   `obj.textsize = int pixels` set Fl_Fontsize
*   `obj.textcolor ==> userdata color` get [Fl_Color](https://www.fltk.org/doc-1.3/group__fl__attributes.html)
*   `obj.textcolor = int|userdata color` set [Fl_Color](https://www.fltk.org/doc-1.3/group__fl__attributes.html)
*   `obj.type ==> str mode` get ( see below )
*   `obj.type = str mode` set ( see below )

(note: `Spinner` does not inherit the methods and properties of
`Group`, although `Fl_Spinner` is implemented as a sub-class of
`Fl_Group`!)

The `type` property / mode of spinner widgets can be set to one of the following values:

*   `"FL_INT_INPUT"`
*   `"FL_FLOAT_INPUT"`