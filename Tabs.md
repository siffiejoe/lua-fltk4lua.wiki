### `Tabs`:

Corresponds to:
[`Fl_Tabs`](http://www.fltk.org/doc-1.3/classFl__Tabs.html)

Inherits from:
[`Group`](Group),
[`Widget`](Widget)

**Constructors**
*   `fl.Tabs( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Tabs{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Group`](Group) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:client_area( *int tabh ) ==> int X, int Y, int W, int H`
    > tabh > 0: tab height, on top  
    > tabh 0: tabs on top  
    > tabh -1: tabs below  
    > tabh < -1: tab height, below  
---
**Properties**
*   properties defined for [`Group`](Group) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.push ==> userdata group` get
    > `obj.push = userdata group` set  
    > ( when clicked on )
*   `obj.value ==> userdata widget` get
    > `obj.value ==> userdata widget` set  
    > ( currently visible widget / tab )