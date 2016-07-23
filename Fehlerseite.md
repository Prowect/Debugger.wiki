Wird der Debugger verwendet, so erzeugt dieser eine Fehlerseite wenn es zu einem Fehler kommt. Hierfür muss man lediglich ein neues Debugger-Objekt erzeugen:

```php
<?php
use Drips\Debugger\Debugger;

$debugger = Debugger::getInstance();
```
> Der Debugger beginnt logischerweise erst dann Fehler abzufangen, sobald er angelegt wurde.  
> *Einige Fehler können über den Debugger nicht abgefangen werden, wie z.B.: Syntaxfehler.*

Der Debugger ist auch notwendig für das Abfangen von Exceptions mittels Handler, weil der `Debugger` den `Handler` registriert. Dementsprechend sollte zwingend ein `Debugger`-Objekt erzeugt werden.  
Die Debugseite kann jederzeit aktiviert und deaktiviert werden. (Standardmäßig ist diese aktiviert!)  
Dafür stehen folgende Methoden zur Verfügung:

 - `enable()` - aktiviert die Debugseite
 - `disable()` - deaktiviert die Debugseite
 - `isEnabled()` - gibt zurück ob die Debugseite aktiviert ist oder nicht

