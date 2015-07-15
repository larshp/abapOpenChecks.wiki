## IF in IF

```abap
IF condition1.
  IF condition2.
    ...
  ENDIF.
ENDIF.
```
Can be reduced to
```abap
IF ( condition1 ) AND ( condition2 ).
  ...
ENDIF.
```
