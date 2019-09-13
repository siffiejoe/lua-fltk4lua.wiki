### Additional module functions:

*   `fl.run() ==> int exit_status`
    > ( 0 on successful exit )  
    > ( supposedly non-zero on errors, but FLTK calls exit directly instead )
*   `fl.wait( *int seconds ) ==> bool visible_windows`
*   `fl.check() ==> bool visible_windows`
    > same as fl.wait(0)
    > calling during a big calculation will keep screen updated
*   `fl.args( table )`
    > parse command line switches
*   `fl.get_system_colors()`
    > read user preference colors from system and use them  
    > to call Fl::foreground(), Fl::background(), and Fl::background2()
*   `fl.scheme() ==> *str mode` get
    > `fl.scheme( *str mode )` set  
    > select mode:  
    *    `"none"` default, resembles Win (95/98/Me/NT/2000) and old GTK/KDE  
    *    `"base"` same as "none"  
    *    `"plastic"` inspired by Aqua on Mac OS X  
    *    `"gtk+"` inspired by Red Hat Bluecurve theme  
    *    `"gleam"` inspired by Clearlooks Glossy scheme
*   `fl.redraw()`
    > redraw all widgets
*   `fl.option( str which_option ) ==> bool enabled` get [Fl_Option](https://www.fltk.org/doc-1.3/classFl.html#a43e6e0bbbc03cad134d928d4edd48d1d)
    > `fl.option( str which_option, bool enabled )` set  
    *   `"OPTION_ARROW_FOCUS"`
    *   `"OPTION_VISIBLE_FOCUS"`
    *   `"OPTION_DND_TEXT"`
    *   `"OPTION_SHOW_TOOLTIPS"`
    *   `"OPTION_FNFC_USES_GTK"`
    *   `"OPTION_LAST"`
*   `fl.open_uri( str uri ) ==> bool success`
    > opens specified Uniform Resource Identifier (URI)
*   `fl.inactive( int|userdata image ) ==> userdata greyed_image`
    > produce copy of image that appears grayed out
*   `fl.contrast( int|userdata fg_color, int|userdata bg_color ) ==> userdata color`
    > returns [Fl_Color](https://www.fltk.org/doc-1.3/Enumerations_8H.html#a8b762953646f8abee866061f1af78a6a) that contrasts with background.  
    > fg_color if sufficient contrast,  
    > otherwise, FL_WHITE or FL_BLACK depending on best contrast
*   `fl.color_average( int|userdata color, int|userdata color ) ==> userdata color`
*   `fl.lighter( int|userdata color ) ==> userdata color`
    > return lighter version of specified color

*   `fl.darger( iu ) == u`

*   `fl.rgb_color( i [, i, i] ) ==> u`
*   `fl.get_color( ui ) ==> i, i, i`
*   `fl.set_color( ui, i, i, i )`
*   `fl.cursor( s, iu, iu )`
*   `fl.shortcut_label( isu ) ==> s`
*   `fl.alert( s )`
*   `fl.beep( ns )`
*   `fl.choice( s, ns, ns, ns ) ==> ns`
*   `fl.color_chooser( ns, ni, ni, ni, ni ) ==> nu`
*   `fl.dir_chooser( s, s, b ) == ns`
*   `fl.file_chooser( s, s, s, b ) ==> ns`
*   `fl.input( s, ns ) ==> ns`
*   `fl.message( s )`
*   `fl.password( s, ns ) ==> ns`
*   `fl.message_hotspot( b )`
*   `fl.message_hotspot() ==> b`
*   `fl.add_fd( i, f, nu )`
*   `fl.remove_fd( i, nu )`


