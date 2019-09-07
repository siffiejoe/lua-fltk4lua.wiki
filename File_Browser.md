### `File_Browser`:

Corresponds to:
[`Fl_File_Browser`](http://www.fltk.org/doc-1.3/classFl__File__Browser.html)

Inherits from:
[`Browser`](Browser),
[`Browser_`](Browser_),
[`Widget`](Widget)

**Constructors**
*   `fl.File_Browser( int X, int Y, int W, int H, *str label ) ==> userdata Widget`
*   `fl.File_Browser{ table entries } ==> userdata Widget` (table constructor syntax)
---
**Functions**
*   methods defined for [`Browser`](Browser) userdata type
*   methods defined for [`Browser_`](Browser_) userdata type
*   methods defined for [`Widget`](Widget) userdata type
*   `obj:load( str dir, str sort function ) ==> bool / *int|*str` ( [sort function](https://www.fltk.org/doc-1.3/group__filenames.html#ga41cd95eb5e898b83d184926e05ad4094) )
     "fl_alphasort",  "fl_casealphasort",  "fl_casenumericsort",  "fl_numericsort" (default)
---
**Properties**
*   properties defined for [`Browser`](Browser) userdata type
*   properties defined for [`Browser_`](Browser_) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.filter ==> str filter` get ( [fl_filename_match](https://www.fltk.org/doc-1.3/group__filenames.html#gac4b44c55216afb84a7a9e75bd8b65793) )
*   `obj.filter = str filter` set ( [fl_filename_match](https://www.fltk.org/doc-1.3/group__filenames.html#gac4b44c55216afb84a7a9e75bd8b65793) )
*   `obj.iconsize ==> int size` get (default 20 pixels)
*   `obj.iconsize = int size` set (default 20 pixels)
*   `obj.textsize ==> int size` get (in pixels)
*   `obj.textsize = int size` set (in pixels)
*   `obj.filetype ==> str mode` get ` (see below)
*   `obj.filetype = str mode` set ` (see below)

(note: `File_Browser` does not inherit the methods and properties of
`Group`, although `Fl_File_Browser` is implemented as a sub-class of
`Fl_Group`!)

The `filetype` property / mode of file browsers can be set to one of the following values:

*   `"FILES"` both files and directories are shown
*   `"DIRECTORIES"` only directories are shown