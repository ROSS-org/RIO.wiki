This function should be called from a model's main function, before attempting to use the ROSSIO system.
This function call is not needed if the command line options are used (see [io_opts](io_opts)).

Function:
`void io_init(int files, int partitions)`

Declaration: [io.h](http://github.com/gonsie/ROSSIO/blob/master/io.h)

Definition: [io-mpi.c](http://github.com/gonsie/ROSSIO/blob/master/io-mpi.c)

The `files` parameter sets the number of data files within the checkpoint. 
Partition data will be distributed evenly across these files.

The `partitions` parameter sets the total number of partitions within the checkpoint. This assumes that each rank has an equal number of partitions. 
