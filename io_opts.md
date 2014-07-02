This function should be called from a models main function, just before or after the `tw_opt_add` call for your model. This must be called before `tw_init`.


Function:
`void io_opts()`

Declaration: [io.h](http://github.com/gonsie/ROSSIO/blob/master/io.h)

Definition: [io-mpi.c](http://github.com/gonsie/ROSSIO/blob/master/io-mpi.c)

This adds the following command-line options:

- `--io-files=n` where *n* is the number of files within the checkpoint
- `--io-parts=n` where *n* is the total number of partitions within the checkpoint. Currently, it is assumed that each rank has an equal number of partitions. 
- `--io-ppr=n` where *n* is the number of partitions per MPI-rank. When set on the command line, each MPI-rank has the same number of partitions. 