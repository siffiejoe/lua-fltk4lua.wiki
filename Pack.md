### `Pack`:

Corresponds to:
[`Fl_Pack`](http://www.fltk.org/doc-1.3/classFl__Pack.html)

Inherits from:
[`Group`](Group),
[`Widget`](Widget)

**Constructors**

fl.Adjuster( int X, int Y, int W, int H, *str label ) ==> userdata Widget`

*   `fl.Pack( i, i, i, i, ns ) ==> u`
*   `fl.Pack( t ) ==> u` (table constructor syntax)
---
**Functions**
*   methods defined for the [`Group`](Group) userdata type
*   methods defined for the [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for the [`Group`](Group) userdata type
*   properties defined for the [`Widget`](Widget) userdata type
*   `obj.spacing ==> int padding` get ( pixels between children )
*   `obj.spacing = int padding` set ( pixels between children )
*   `obj.horizontal ==> bool status` get ( Fl_Group::type() )
*   `obj.type ==> str mode` get ( see below )
*   `obj.type = str mode` set ( see below )

The `type` property / mode of pack widgets can be set to one of the following values:

*   `"VERTICAL"`
*   `"HORIZONTAL"`