Last statement is RETURN or CLEAR

Remove the RETURN statement, and the program will work the same.

```abap
...
  IF p_subrut[] IS INITIAL.
    WRITE: / 'foobar'.
    RETURN.
  ENDIF.
ENDFORM. 
```
Can be reduced to
```abap
...
  IF p_subrut[] IS INITIAL.
    WRITE: / 'foobar'.
  ENDIF.
ENDFORM. 
```

### Configuration
![Configuration](img/default_conf.png)