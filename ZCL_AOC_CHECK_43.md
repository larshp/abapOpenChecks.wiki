## Parameter name can be omitted

Only works for functional style method calls, probably does not work very well for nested method calls.

Example:

```abap
lo_column = lo_columns->get_column( columnname = 'FOOBAR' ).
```

can be changed to

```abap
lo_column = lo_columns->get_column( columnname = 'FOOBAR' ).
```

### Configuration
![Configuration](img/default_conf.png)