<a>http://www.digitalamit.com/article/regular_expression.phtml</a>

[https://www.regular-expressions.info/](https://www.regular-expressions.info/)

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Command</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
    <th class="tg-yw4l"><b>Example</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">(\d{n})</td>
    <td class="tg-yw4l">
        <pre> \d => Match the decimals 0-9
 {} => how many letters you will allow
 () => create a numbered capturing group
        </pre></td>
    <td class="tg-yw4l">
<pre>
import re
s = """
root  1562  9960  0 20:38 pts/4    00:00:00 python
root  1564  5023  0 20:38 pts/0    00:00:00 python
"""
print re.findall(r"(\d{4})", s)
# ['1562', '9960', '1564', '5023']
print re.findall(r"(\d{4})\s*(\d{4})", s)
# [('1562', '9960'), ('1564', '5023')]
print re.findall(r"\d{4}\s*\d{4}", s)
# ['1562  9960', '1564  5023']
</pre>
</td>
  </tr>
</table>