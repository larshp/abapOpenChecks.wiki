## Concatenation of string templates

Examples:

`| WHERE| && | { lv_filter } |` can be replaced with `| WHERE { lv_filter } |`

`lv_foo && |moo { lv_bar }|` can be replaced with `|{ lv_foo }moo { lv_bar }|`

### Configuration
![Configuration](img/default_conf.png)