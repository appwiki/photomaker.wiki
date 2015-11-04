====== Tags ======

Tags are placeholders that can be used in expressions to make your watch face dynamic. They can be used in [[Lua]] scripts or simply be printed.

All properties that accept tags will open a tag picker dialog when clicking the little triangle next to the property value. The selected tag will be inserted at the cursor position.
===== Date Tags =====

^ Tag      ^ Description                       ^ Example   ^
| {dd}     | Day in month                      | 9         |
| {ddz}    | Day in month (with leading zero)  | 09        |
| {ddy}    | Day in year                       | 282       |
| {ddw2}   | Day of week                       | Th        |
| {ddw}    | Day of week                       | Thu       |
| {ddww}   | Day of week                       | Thursday  |
| {ddw0}   | Day of week (Sun = 0, Sat = 6)    | 5         |