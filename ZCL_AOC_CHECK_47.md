## RFC call error handling

Add EXCEPTIONS including MESSAGE, this will make it easier to debug in the future in case the call fails.

```abap
    EXCEPTIONS
      system_failure        = 1 MESSAGE lv_msg
      communication_failure = 2 MESSAGE lv_msg
      resource_failure      = 3.
```

### Configuration
![Configuration](img/default_conf.png)