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

Note: does not work very well with pragmas

### Configuration
![Configuration](img/default_conf.png)