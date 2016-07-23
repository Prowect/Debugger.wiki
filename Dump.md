Zusätzlich verfügt der Debugger über eine Funktion `dump()` die als Alternative zu `var_dump()` und `print_r()` benutzt werden kann.

Im Gegensatz zu den bestehenden PHP-Funktionen verfügt diese über eine formatierte HTML-Ausgabe.

### Beispiel

```php
<?php
$var = array("a", "b", 1, 3);
dump($var);
```

> Die Ausgabe von `dump()` wird in die Debugbar umgeleitet und ist somit nur Kombination mit der Debugbar verwendbar!