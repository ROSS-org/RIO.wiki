This function is provided by the model developer.
It should be the first argument for the [io_lptype](io_lptype) struct.

- Function prototype: `void serialize_f(void *state, void *buffer, tw_lp *lp);`
- Definition: model-driver.c


Note that the first variable is the model state.
A model might implement this function in the following way:

```
void phold_serialize (phold_state *s, void * buffer, tw_lp * lp) {
    s->dummy_state = lp->gid + (100 * g_tw_mynode);
    printf("Storing Dummy %ld on %lu\n", s->dummy_state, lp->gid);
    memcpy(buffer, s, sizeof(phold_state));
    return;
}
```