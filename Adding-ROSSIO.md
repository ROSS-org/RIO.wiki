To support ROSSIO within your model, there are few things you'll need to do.

1. Link the ROSSIO library
  - Link with your target in [CMake](CMake)
  - `#include` [io.h](http://github.com/gonsie/ROSSIO/blob/master/io.h) in your model program
1. Init the ROSSIO system
  - Use the [command line](io_opts) options added by [io_opts](io_opts).
  - Or use the [init function](io_init).
2. Make a call to save or load the checkpoint
  - *Update me!*