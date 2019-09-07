### `Image` (abstract):

Corresponds to:
[`Fl_Image`](http://www.fltk.org/doc-1.3/classFl__Image.html)

**Functions**
*   `obj:color_average( int|userdata Fl_Color, double image )` [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) ( blend amount: 0.0 no image, to 1.0 full image shown )
*   `obj:desaturate()` ( convert to [greyscale](https://www.fltk.org/doc-1.3/classFl__Image.html#a228a8a1104eb4ba616d0649d79a4956f) )
*   `obj:inactive()` ( copy appears [greyed](https://www.fltk.org/doc-1.3/classFl__Image.html#aeaf2391ad1c94e246877188851861f5e) out )
*   `obj:uncache()` ( [delete](https://www.fltk.org/doc-1.3/classFl__Image.html#afde690f970347951cd3ee3ca6a255a33) cache data )
---
**Properties**
*   `obj.d ==> int depth` [get](https://www.fltk.org/doc-1.3/classFl__Image.html#af71d5ba43e3b624d25c2a578cb7a45e7) ( 0 bitmaps, 1 pixmaps, and 1 to 4 color images )
*   `obj.d = int depth` [set](https://www.fltk.org/doc-1.3/classFl__Image.html#a18590218a8cec61d9f5de1abd125d0e9) ( 0 bitmaps, 1 pixmaps, and 1 to 4 color images )
*   `obj.h ==> int height` [get](https://www.fltk.org/doc-1.3/classFl__Image.html#aef3567278e27544da6fb8b674d367b6c) ( in pixels )
*   `obj.h = int height` [set](https://www.fltk.org/doc-1.3/classFl__Image.html#a64dbb6fe30e3080a24f718231b371a17) ( in pixels )
*   `obj.w ==> int width` [get](https://www.fltk.org/doc-1.3/classFl__Image.html#a7cf92084aede6baa2bdb00caa8f5a010) ( in pixels )
*   `obj.w = int width` [set](https://www.fltk.org/doc-1.3/classFl__Image.html#ac99df85a5ccd161b2b39042231aa2985) ( in pixels )