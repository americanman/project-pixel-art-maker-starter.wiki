note 

```
<td></td>
<td bgcolor="#000000"></td>
```
<pre>
if outerHTML is <td><
  no change
else change to white.

let string1 = $(this)[0].outerHTML
let string2 = $(this)[0].outerHTML

if string1 is "<td><"
  no change
else change to white.
$(this)[0].outerHTML = #ffffff
</pre>
