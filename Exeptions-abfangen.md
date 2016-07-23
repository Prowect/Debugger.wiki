Sobald eine Exception geworfen wird, die nicht abgefangen wurde, wird ein Event ausgelöst. Dieses Event kann abgefangen werden und anschließend separat behandelt werden.

### Beispiel

```php
<?php
use Drips\Debugger\Handler;

// Anstelle von {EXCEPTION_NAME} gehört natürlich der jeweilige Name der Exception eingetragen.
Handler::on("{EXCEPTION_NAME}", function()){
    echo "FEHLER!!";
    return true;
});
```

> Der Rückgabewert der Funktion gibt an, ob sie bereits die Fehlerbehandlung vorgenommen haben oder nicht. Wird `true` zurückgegeben, so wird keine Fehlerseite erzeugt. Wird jedoch `false` zurückgegeben wird keine Fehlerseite erzeugt.






