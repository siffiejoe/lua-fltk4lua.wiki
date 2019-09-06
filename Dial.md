### `Dial`:

Corresponds to:
[`Fl_Dial`](http://www.fltk.org/doc-1.3/classFl__Dial.html)

Inherits from:
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Dial( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Dial{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Valuator`](Valuator) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:angles( int min, int max )` set
---
**Properties**
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.angle1 ==> int angle` get
*   `obj.angle1 = int angle` set
*   `obj.angle2 ==> int angle` get
*   `obj.angle2 = int angle` set
*   `obj.type ==> str mode` get (see below)
*   `obj.type = str mode` set (see below)

The `type` property / mode of dials can be set to one of the following
values:

*   `"FL_NORMAL_DIAL"` (default)
*   `"FL_FILL_DIAL"`
*   `"FL_LINE_DIAL"`