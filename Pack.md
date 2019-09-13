### `Pack`:

Corresponds to:
[`Fl_Pack`](http://www.fltk.org/doc-1.3/classFl__Pack.html)

Inherits from:
[`Group`](Group),
[`Widget`](Widget)

**Constructors**
*   `fl.Pack( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Pack{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Group`](Group) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Group`](Group) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.spacing ==> int padding` get
    > `obj.spacing = int padding` set  
    > ( pixels between children )
*   `obj.horizontal ==> bool status` get
    > ( Fl_Group::type() )
*   `obj.type ==> str mode` get
    > `obj.type = str mode` set  
select mode:
    *   `"VERTICAL"`
    *   `"HORIZONTAL"`