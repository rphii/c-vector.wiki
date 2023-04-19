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

# V_set_at
# V_insert_at
# V_push_front
# V_push_back
# V_get_at
# V_get_front
# V_get_back

# A_pop_front
# A_pop_back