### `Clock_Output`:

Corresponds to:
[`Fl_Clock_Output`](http://www.fltk.org/doc-1.3/classFl__Clock__Output.html)

Inherits from:
[`Widget`](Widget)

**Constructors**
*   `fl.Clock_Output( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Clock_Output{ table } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:setvalue( int H, int m, int s )` (corresponds to  
    `Fl_Clock_Output::value(int H, int m, int s)`)
---
**Properties**
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.hour ==> int Hour` get
*   `obj.minute ==> int Min` get
*   `obj.second ==> int Sec` get
*   `obj.type ==> str mode` get (see below)
*   `obj.type = str mode` set (see below)
*   `obj.value ==> int|double time` get (seconds since epoch.  
     type depends on `lua_Integer`)
*   `obj.value = int|double time` set (seconds since epoch.  
     type depends on `lua_Integer`)

The `type` property / mode of clock (output) can be set to one of the following values:

*   `"FL_SQUARE_CLOCK"` (the default)
*   `"FL_ROUND_CLOCK"`