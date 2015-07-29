### Line contains only . or ).

change

```abap
  CALL FUNCTION 'ZASDF'
   EXPORTING
     A_WERKS = p_werks
     .
```

to 

```abap
  CALL FUNCTION 'ZASDF'
   EXPORTING
     A_WERKS = p_werks.
```