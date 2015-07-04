## TRY without CATCH

Remove TRY block, or implement CATCH case

Example:

```abap
TRY.
  lo_obj->method( ).
ENDTRY.
```

can be reduced to

```abap
lo_obj->method( ).
```