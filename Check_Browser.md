### `Check_Browser`:

Corresponds to:
[`Fl_Check_Browser`](http://www.fltk.org/doc-1.3/classFl__Check__Browser.html)

Inherits from:
[`Browser_`](Browser_),
[`Widget`](Widget)

**Constructors**
*   `fl.Check_Browser( int X, int Y, int W, int H, *str label ) ==> userdata Widget`  
*   `fl.Check_Browser{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Browser_`](Browser_) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:add( str text, *bool checked )`
    > ( Add line to browser, set checkbox status )
*   `obj:check_all()`
*   `obj:check_none()`
*   `obj:checked( int line# ) ==> bool checked` get
    > `obj:checked( int line#, bool checked )` set  
    > checkbox status
*   `obj:clear()`
    > remove every item from browser
*   `obj:remove( int line# ) ==> int #lines_left`
*   `obj:set_checked( int line# )`
    > ( same as `obj:checked( line#, 1 )` )
*   `obj:text( int line# ) ==> *str line_text`
---
**Properties**
*   properties defined for [`Browser_`](Browser_) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.value ==> int current line#`
*   `obj.nitems ==> int #lines`
*   `obj.nchecked ==> #lines checked`

(note: `Check_Browser` does not inherit the methods and properties of
`Group`, although `Fl_Check_Browser` is implemented as a sub-class of
`Fl_Group`!)