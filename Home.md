# fltk4lua -- Lua Binding to the Fast Light Tool Kit

[FLTK][1] is a small C++ GUI toolkit portable to the MS Windows,
Linux, and Mac OSX operating systems. **fltk4lua** is a binding to
this C++ toolkit, which allows you to create GUIs from within Lua
scripts.

**fltk4lua** is available via the [LuaRocks package manager][2]. For
details about building/installing the module see [here](building).

Although FLTK is a small GUI toolkit, it still has many classes and
functions. **fltk4lua** currently exports more than 50 different
userdata types and hundreds of C++ functions. Fortunately the Lua API
is [very close to the C++ API](luavscpp), so you can use the
[official FLTK documentation][3], and look at the Lua examples in the
repository, or at the source code.

  [1]:  http://www.fltk.org/
  [2]:  http://luarocks.org/
  [3]:  http://www.fltk.org/doc-1.3/index.html

However, here is a list of userdata types/functions/properties that
are available in Lua. The format of the listing (especially the
function prototypes) is specified [here](formatspec).

*   [`Image` (abstract)](image)
*   [`Shared_Image`](shared_image)
*   [`Widget` (abstract)](widget)
*   [`Box`](box)
*   [`Button`](button)
*   [`Light_Button`](light_button)
*   [`Check_Button`](check_button)
*   [`Repeat_Button`](repeat_button)
*   [`Return_Button`](return_button)
*   [`Round_Button`](round_button)
*   [`Chart`](chart)
*   [`Clock_Output`](clock_output)
*   [`Clock`](clock)
*   [`Group`](group)
*   [`Browser_` (abstract)](browser_)
*   [`Browser`](browser)
*   [`File_Browser`](file_browser)
*   [`Check_Browser`](check_browser)
*   [`Color_Chooser`](color_chooser)
*   [`Input_Choice`](input_choice)
*   [`Pack`](pack)
*   [`Scroll`](scroll)
*   [`Spinner`](spinner)
*   [`Tabs`](tabs)
*   [`Tile`](tile)
*   [`Window`](window)
*   [`Wizard`](wizard)
*   [`Input`](input)
*   [`File_Input`](file_input)
*   [`Menu` (abstract)](menu)
*   [`Choice`](choice)
*   [`Menu_Bar`](menu_bar)
*   [`Menu_Button`](menu_button)
*   [`Progress`](progress)
*   [`Valuator` (abstract)](valuator)
*   [`Adjuster`](adjuster)
*   [`Counter`](counter)
*   [`Dial`](dial)
*   [`Roller`](roller)
*   [`Slider`](slider)
*   [`Scrollbar`](scrollbar)
*   [`Value_Slider`](value_slider)
*   [`Value_Input`](value_input)
*   [`Value_Output`](value_output)
*   [additional module functions](functions)

