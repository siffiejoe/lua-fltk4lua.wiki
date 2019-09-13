### `Scrollbar`:

Corresponds to:
[`Fl_Scrollbar`](http://www.fltk.org/doc-1.3/classFl__Scrollbar.html)

Inherits from:
[`Slider`](Slider),
[`Valuator`](Valuator),
[`Widget`](Widget)

**Constructors**
*   `fl.Scrollbar( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Scrollbar{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Slider`](Slider) userdata type
*   methods defined for [`Valuator`](Valuator) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:setvalue( int pos, int windowSize, int first, int total )`
    > ( lines.  corresponds to `Fl_Scrollbar::value(int, int, int, int)` )
---
**Properties**
*   properties defined for [`Slider`](Slider) userdata type
*   properties defined for [`Valuator`](Valuator) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.value ==> int pos` get
    > `obj.value = int pos` set
*   `obj.linesize ==> int step` get
    > `obj.linesize = int step` set