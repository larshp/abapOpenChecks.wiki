## TRY without CATCH

Remove TRY block, or implement CATCH case

Example:

```
TRY.
  zcl_class->method( ).
ENDTRY.
```

can be reduced to

```
  zcl_class->method( ).
```