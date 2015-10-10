## Interface Format Spec

The function/property prototypes are listed using the following
format:

*   Lua types are abbreviated as:  `nil=n`, `boolean=b`, `integer=i`,
    `number=d` (think `double`), `string=s`, `function=f`,
    `userdata=u`, `coroutine=c`, `table=t`, `any (non-nil)=a`.
    Alternative types are concatenated together, so e.g.  `nu` means
    `nil` or `userdata`.
*   Parameters at the end of the parameter list which also accept
    `nil` can be left out as usual (optional parameters).
*   Boolean parameters accept any Lua value that is interpreted as
    true-ish/false-y as usual, so a boolean parameter at the end of
    the parameter list is optional as well.
*   There are a few exceptions where the number of arguments is used
    to select an overloaded C++ method, but those cases are rare.
    Usually such functions are listed multiple times with different
    prototypes.
*   Sometimes (groups of) optional arguments are explicitly marked
    using square brackets.

If a function and a property have the same name, the function always
takes precedence, and methods/properties defined on the sub-class take
precedence over inherited ones.

