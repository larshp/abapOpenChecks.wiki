Welcome to the abapOpenChecks wiki!


### CHECK_01 - IF in IF
```
IF condition1.
  IF condition2.
    ...
  ENDIF.
ENDIF.
```
Can be reducded to
```
IF ( condition1 ) AND ( condition2 ).
  ...
ENDIF.
```

### CHECK_02 - EXIT outside of loop
Only use EXIT inside loops, use RETURN to end current processing block

### CHECK_03 - TRY without CATCH
Remove TRY block, or implement CATCH case

### CHECK_04 - Line length
Check line length, default = max 90 characters
Only 72(?) characters shown in short dumps and in 2 column program compare

### CHECK_05 - 7 bit ASCII
Error if source code contains non 7 bit ASCII characters

### CHECK_06 - Check for use of pretty printer
check for use of pretty printer

### CHECK_07 - functional writing style for CALL METHOD
functional writing style for CALL METHOD
