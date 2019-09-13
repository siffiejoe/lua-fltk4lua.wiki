### `Menu_Button`:

Corresponds to:
[`Fl_Menu_Button`](http://www.fltk.org/doc-1.3/classFl__Menu__Button.html)

Inherits from:
[`Menu`](Menu),
[`Widget`](Widget)

**Constructors**
*   `fl.Menu_Button( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Menu_Button{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Menu`](Menu) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Menu`](Menu) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.type ==> str mode` get
    > `obj.type = str mode` set  
select mouse button(s) that activate menu:
    *   `"NOPOPUP"`
    *   `"POPUP1"`
    *   `"POPUP2"`
    *   `"POPUP12"`
    *   `"POPUP3"` ( usually what you want )
    *   `"POPUP13"`
    *   `"POPUP23"`
    *   `"POPUP123"`