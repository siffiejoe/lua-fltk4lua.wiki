### `Roller`:

Corresponds to:
[`Fl_Roller`](http://www.fltk.org/doc-1.3/classFl__Roller.html)

Inherits from:
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Roller( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Roller{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for the [`Valuator`](Valuator) userdata type
*   methods defined for the [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.type ==> str mode` get ( see below )
*   `obj.type = str mode` set ( see below )

The `type` property / mode of roller widgets can be set to one of the following values:

*   `"FL_VERTICAL"`
*   `"FL_HORIZONTAL"`