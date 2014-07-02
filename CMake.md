*Note that ROSSIO is currently only included with the [gonsie/SR](http://github.com/gonsie/SR) fork of ROSS.*

Here is a sample CMakeLists.txt file for your model:

```
INCLUDE_DIRECTORIES(${ROSS_SOURCE_DIR} ${ROSS_BINARY_DIR})
INCLUDE_DIRECTORIES(${ROSSIO_SOURCE_DIR})
ADD_EXECUTABLE(model model.c model.h)
TARGET_LINK_LIBRARIES(model ROSS ROSSIO) 
```

The important items to note:

1. You must `INCLUDE_DIRECTORIES(${ROSSIO_SOURCE_DIR})` before you `ADD_EXECUTABLE`
2. In the `TARGET_LINK_LIBRARIES` command, ROSSIO should be listed *after* ROSS, since ROSSIO depends upon ROSS.


