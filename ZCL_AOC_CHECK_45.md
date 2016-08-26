## Use expressions

#### Use lines( ) expression

```abap
DESCRIBE TABLE lt_table LINES lv_lines
```
Can be reduced to
```abap
lv_lines = lines( lt_table ).
```
Sometimes lv_lines is only used once after this, in this case consider removing the variable and replacing with the expression.

#### Use NEW abc( ) expression
```abap
DATA: lo_foo TYPE REF TO zcl_foobar.
CREATE OBJECT lo_foo
  EXPORTING
    iv_moo = 'ABC'.
```
Can be reduced to
```abap
DATA(lo_moo) = NEW zcl_foobar( 'ABC' ).
```

#### Declare variable in LOOP statement
```abap
DATA: ls_foo LIKE LINE OF lt_table.
LOOP AT lt_table INTO ls_foo.
   ...
ENDLOOP.
```
Can be reduced to
```abap
LOOP AT lt_table INTO DATA(ls_foo).
   ...
ENDLOOP.
```
Similarily with FIELD-SYMBOLS

#### Use condense( )
todo

#### Use concate_lines_of( )
todo

#### Use shift_left( ) or shift_right( )
todo

#### Use to_upper( ) or to_lower( )
todo

#### Use translate( )
todo

#### Use string templates
todo

### Configuration
todo