This function is provided by the model developer.
It should be the second argument for the [io_lptype](io_lptype) struct.

- Function prototype: `void deserialize_f(void *state, void *buffer, tw_lp *lp);`
- Definition: model-driver.c


```
void phold_deserialize (phold_state *s, void * buffer, tw_lp *lp) {
    memcpy(s, buffer, sizeof(phold_state));
    printf("Found Dummy %ld on %lu\n", s->dummy_state, lp->gid);
    return;
}
```