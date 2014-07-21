This functionality is meant to work with [SR](https://github.com/gonsie/SR).
Specifically, see [this wiki page](tw_lp_setup_types).
While you *do not* need to use `tw_lp_setup_types` for IO, it is highly recommended. 
If you have more than one LP type, you *do* need to implement your own type mapping function.
This mapping function should have the prototype: `tw_lpid tw_typemap_f (tw_lpid gid)` and be assigned to the `g_tw_lp_typemap` global variable. 

