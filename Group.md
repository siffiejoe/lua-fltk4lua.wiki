### `Group`:

Corresponds to:
[`Fl_Group`](http://www.fltk.org/doc-1.3/classFl__Group.html)

Inherits from:
[`Widget`](Widget)

**Constructors**
*   `fl.Group( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.Group{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Widget`](Widget) userdata type
*   `fl.Group.current() ==> *userdata Fl_Group` get ( [Fl_Group](https://www.fltk.org/doc-1.3/classFl__Group.html) )
*   `fl.Group.current( *userdata Fl_Group )` set ( [Fl_Group](https://www.fltk.org/doc-1.3/classFl__Group.html) )
*   `obj:add( userdata Widget )` ( move widget to end of current group )
*   `obj:add_resizable( userdata Widget )` ( add and make resizable )
*   `obj:begin()` ( Sets current group so you can build widget tree )
*   `obj:begin_group()` ( same as `obj:begin()` )
*   `obj:child( int location ) ==> userdata array` ( Returns [array()](https://www.fltk.org/doc-1.3/classFl__Group.html#ab5a03e490bb0dc19f8da7e3e4acdca17)[location] )
*   `obj:clear()` ( Deletes all child widgets from memory recursively )
*   `obj:end_group()` ( corresponds to `Fl_Group::end()` )
*   `obj:find( userdata widget ) ==> int index`
*   `obj:insert( userdata widget, int index )`
*   `obj:remove( int index )`
---
**Properties**
*   properties defined for the [`Widget`](Widget) userdata type
*   `obj.children ==> int #widgets` ( # child widgets group has )
*   `obj.resizable ==> *userdata widget` get ( [resizable](https://www.fltk.org/doc-1.3/classFl__Group.html#afd220e45e1ac817bde7d6a25fdf74e37) )
*   `obj.resizable = *userdata widget` set ( [resizable](https://www.fltk.org/doc-1.3/classFl__Group.html#afd220e45e1ac817bde7d6a25fdf74e37) )
*   `obj.clip_children ==> bool clipped` ( 1 if group clips widgets to bounding box )
*   `obj.clip_children = bool clip` ( 1 if group clips widgets to bounding box )