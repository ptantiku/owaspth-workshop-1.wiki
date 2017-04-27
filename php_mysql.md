# PHP MySQL Extension
_**deprecated since PHP 5.5.0**_

### Normal (Vulnerable)
```php
$query = '%'.$_GET['query'].'%';
mysql_query("select * from books where title like '".$query."' limit 10");
```

### Escaping
[mysql_real_escape_string()](http://php.net/manual/en/function.mysql-real-escape-string.php)
escapes special characters, i.e. `\x00`, `\n`, `\r`, `\`, `'`, `"` and `\x1a`

```php
$query = '%'.$_GET['query'].'%';
mysql_query("select * from books where title like '".mysql_real_escape_string($query)."' limit 10");
```