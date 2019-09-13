### `File_Input`:

Corresponds to:
[`Fl_File_Input`](http://www.fltk.org/doc-1.3/classFl__File__Input.html)

Inherits from:
[`Input`](Input),
[`Widget`](Widget)

**Constructors**
*   `fl.File_Input( int X, int Y, int W, int H, *str label ) ==> userdata Widget
*   `fl.File_Input{ table entries } ==> userdata Widget`
    > ( table constructor syntax )
---
**Functions**
*   methods defined for [`Input`](Input) userdata type
*   methods defined for [`Widget`](Widget) userdata type
---
**Properties**
*   properties defined for [`Input`](Input) userdata type
*   properties defined for [`Widget`](Widget) userdata type
*   `obj.value ==> str pathname` get
    > `obj.value = str pathname` set
*   `obj.errorcolor ==> userdata color` get
    > `obj.errorcolor = int|userdata color` set  
    > ( [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) )
*   `obj.down_box ==> str boxtype` get
    > `obj.down_box = str boxtype` set  
    > select [Fl_Boxtype](https://www.fltk.org/doc-1.3/Enumerations_8H.html#ae48bf9070f8541de17829f54ccacc6bc):
    *    `"FL_NO_BOX"`
    *    `"FL_FLAT_BOX"`
    *    `"FL_UP_BOX"`
    *    `"FL_DOWN_BOX"`
    *    `"FL_UP_FRAME"`
    *    `"FL_DOWN_FRAME"`
    *    `"FL_THIN_UP_BOX"`
    *    `"FL_THIN_DOWN_BOX"`
    *    `"FL_THIN_UP_FRAME"`
    *    `"FL_THIN_DOWN_FRAME"`
    *    `"FL_ENGRAVED_BOX"`
    *    `"FL_EMBOSSED_BOX"`
    *    `"FL_ENGRAVED_FRAME"`
    *    `"FL_EMBOSSED_FRAME"`
    *    `"FL_BORDER_BOX"`
    *    `"_FL_SHADOW_BOX"`
    *    `"FL_BORDER_FRAME"`
    *    `"_FL_SHADOW_FRAME"`
    *    `"_FL_ROUNDED_BOX"`
    *    `"_FL_RSHADOW_BOX"`
    *    `"_FL_ROUNDED_FRAME"`
    *    `"_FL_RFLAT_BOX"`
    *    `"_FL_ROUND_UP_BOX"`
    *    `"_FL_ROUND_DOWN_BOX"`
    *    `"_FL_DIAMOND_UP_BOX"`
    *    `"_FL_DIAMOND_DOWN_BOX"`
    *    `"_FL_OVAL_BOX"`
    *    `"_FL_OSHADOW_BOX"`
    *    `"_FL_OVAL_FRAME"`
    *    `"_FL_OFLAT_BOX"`
    *    `"_FL_PLASTIC_UP_BOX"`
    *    `"_FL_PLASTIC_DOWN_BOX"`
    *    `"_FL_PLASTIC_UP_FRAME"`
    *    `"_FL_PLASTIC_DOWN_FRAME"`
    *    `"_FL_PLASTIC_THIN_UP_BOX"`
    *    `"_FL_PLASTIC_THIN_DOWN_BOX"`
    *    `"_FL_PLASTIC_ROUND_UP_BOX"`
    *    `"_FL_PLASTIC_ROUND_DOWN_BOX"`
    *    `"_FL_GTK_UP_BOX"`
    *    `"_FL_GTK_DOWN_BOX"`
    *    `"_FL_GTK_UP_FRAME"`
    *    `"_FL_GTK_DOWN_FRAME"`
    *    `"_FL_GTK_THIN_UP_BOX"`
    *    `"_FL_GTK_THIN_DOWN_BOX"`
    *    `"_FL_GTK_THIN_UP_FRAME"`
    *    `"_FL_GTK_THIN_DOWN_FRAME"`
    *    `"_FL_GTK_ROUND_UP_BOX"`
    *    `"_FL_GTK_ROUND_DOWN_BOX"`
    *    `"_FL_GLEAM_UP_BOX"`
    *    `"_FL_GLEAM_DOWN_BOX"`
    *    `"_FL_GLEAM_UP_FRAME"`
    *    `"_FL_GLEAM_DOWN_FRAME"`
    *    `"_FL_GLEAM_THIN_UP_BOX"`
    *    `"_FL_GLEAM_THIN_DOWN_BOX"`
    *    `"_FL_GLEAM_ROUND_UP_BOX"`
    *    `"_FL_GLEAM_ROUND_DOWN_BOX"`
    *    `"FL_FREE_BOXTYPE"`