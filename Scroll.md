### `Scroll`:

Corresponds to:
[`Fl_Scroll`](http://www.fltk.org/doc-1.3/classFl__Scroll.html)

Inherits from:
[`Group`](Group),
[`Widget`](Widget)
**Constructors**
*   `fl.Scroll( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Scroll{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Group`](Group) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:clear()` ( Clear all but scrollbars )
*   `obj:scroll_to( int X, int Y )`
---
**Properties**
*   properties defined for [`Group`](Group) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.xposition ==> int X` get
*   `obj.yposition ==> int Y` get
*   `obj.scrollbar ==> userdata` get ( [Fl_Scrollbar](https://www.fltk.org/doc-1.3/classFl__Scrollbar.html) )
*   `obj.hscrollbar ==> userdata` get ( [Fl_Scrollbar](https://www.fltk.org/doc-1.3/classFl__Scrollbar.html) )
*   `obj.scrollbar_size ==> int size` get ( in pixels )
*   `obj.scrollbar_size = int size` set ( in pixels )
*   `obj.type ==> str mode` get ( see below )
*   `obj.type = str mode` set ( see below )

The `type` property / mode of scroll widgets can be set to one of the
following values to select which scrollbar(s) are shown:

*    `"NO_SCROLLBARS"`
*    `"HORIZONTAL"`
*    `"VERTICAL"`
*    `"BOTH"`
*    `"HORIZONTAL_ALWAYS"`
*    `"VERTICAL_ALWAYS"`
*    `"BOTH_ALWAYS"`