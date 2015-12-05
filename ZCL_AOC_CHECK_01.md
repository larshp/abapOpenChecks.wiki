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

or
```abap
ELSE.
  IF condition.
    ...
  ENDIF.
ENDIF.
```
Can be reduced to
```abap
ELSEIF condition.
  ...
ENDIF.
```

### Configuration
![Configuration](img/default_conf.png)