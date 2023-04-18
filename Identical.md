This addresses all the functions that the programmer can interface with identically, regardless if the vector is `BY_VAL` or `BY_REF`.

Theoretical implementations include, but are not limited to:
```c
VEC_INCLUDE(A, A, size_t, BY_VAL);
VEC_IMPLEMENT(A, A, size_t, BY_VAL, 0);
```
```c
VEC_INCLUDE(A, A, size_t, BY_REF);
VEC_IMPLEMENT(A, A, size_t, BY_REF, 0);
```

# A_zero
# A_recycle
# A_resize
# A_free
# A_reserved
# A_shrink
# A_realign (TODO: merge with shrink)
# A_pop_front
# A_pop_back