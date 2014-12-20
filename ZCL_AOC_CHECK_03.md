## TRY without CATCH

Remove TRY block, or implement CATCH case

Example:

```
TRY.
  lo_obj->method( ).
ENDTRY.
```

can be reduced to

```
lo_obj->method( ).
```