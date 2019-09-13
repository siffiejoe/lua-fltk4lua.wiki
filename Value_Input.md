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
*   `obj.textfont  [get: s; set: is]`
*   `obj.textsize  [get: i; set: i]`
*   `obj.textcolor  [get: u; set: iu]`
*   `obj.cursor_color  [get: u; set: iu]`