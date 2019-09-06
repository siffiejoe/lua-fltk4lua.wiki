### `Button`:

Corresponds to:
[`Fl_Button`](http://www.fltk.org/doc-1.3/classFl__Button.html)

Inherits from:
[`Widget`](Widget)

**Constructors**
*   `fl.Button( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Button{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:clear()` (same as obj.value = 0)
*   `obj:set()` (same as obj.value = 1)
*   `obj:setonly()` (button on + others in group off)
---
**Properties**
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.value ==> bool status` get ( 1 on, 0 off )
*   `obj.value = int status` set ( > 0 on, 0 off )
*   `obj.down_box ==> str Fl_Boxtype` get [Fl_Boxtype](https://www.fltk.org/doc-1.3/Enumerations_8H.html#ae48bf9070f8541de17829f54ccacc6bc)
*   `obj.down_box = str Fl_Boxtype` set [Fl_Boxtype](https://www.fltk.org/doc-1.3/Enumerations_8H.html#ae48bf9070f8541de17829f54ccacc6bc)
*   `obj.shortcut ==> userdata` (shortcut [key](https://www.fltk.org/doc-1.3/group__fl__events.html#ga12be48f03872da009734f557d1e761bc))
*   `obj.shortcut = int|str|userdata` (shortcut [key](https://www.fltk.org/doc-1.3/group__fl__events.html#ga12be48f03872da009734f557d1e761bc))
*   `obj.down_color ==> userdata` get [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a)
*   `obj.down_color = int|userdata` set [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a)
*   `obj.type ==> str mode` get (see below)
*   `obj.type = str mode` set (see below)

Different behavior for the button can be selected by setting its
`type` property / mode to one of:

*   `"FL_NORMAL_BUTTON"` (the default)
*   `"FL_TOGGLE_BUTTON"`
*   `"FL_RADIO_BUTTON"`

