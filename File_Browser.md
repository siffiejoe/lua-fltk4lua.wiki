### `File_Browser`:

Corresponds to:
[`Fl_File_Browser`](http://www.fltk.org/doc-1.3/classFl__File__Browser.html)

Inherits from:
[`Browser`](Browser),
[`Browser_`](Browser_),
[`Widget`](Widget)

**Constructors**
*   `fl.File_Browser( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.File_Browser{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Browser`](Browser) userdata type
*   methods defined for [`Browser_`](Browser_) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:load( str dir, str sort_function ) ==> bool / *int|*str`  
select [sort_function](https://www.fltk.org/doc-1.3/group__filenames.html#ga41cd95eb5e898b83d184926e05ad4094):
    *    `"fl_alphasort"`
    *    `"fl_casealphasort"`
    *    `"fl_casenumericsort"`
    *    `"fl_numericsort"` ( default )
---
**Properties**
*   properties defined for [`Browser`](Browser) userdata type
*   properties defined for [`Browser_`](Browser_) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.filter ==> str filter` get
    > `obj.filter = str filter` set  
    > ( [fl_filename_match](https://www.fltk.org/doc-1.3/group__filenames.html#gac4b44c55216afb84a7a9e75bd8b65793) )
*   `obj.iconsize ==> int pixels` get
    > `obj.iconsize = int pixels` set  
    > ( default 20 )
*   `obj.textsize ==> int pixels` get
    > `obj.textsize = int pixels` set
*   `obj.filetype ==> str mode` get
    > `obj.filetype = str mode` set  
    > select mode:
    *   `"FILES"` both files and directories are shown
    *   `"DIRECTORIES"` only directories are shown

( note: `File_Browser` does not inherit methods and properties of`Group`,  
although `Fl_File_Browser` is implemented as a sub-class of `Fl_Group`! )