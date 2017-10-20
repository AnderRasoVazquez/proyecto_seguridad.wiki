- Como usar la clase Conexion:
```php
require_once 'includes/DB/Conexion.php';

$con = new Conexion();

$res = $con->query('select * from usuario');

while ($row = $res->fetch_object()) {
    echo $row->dni . "\t" . $row->nombre . " " . $row->apellidos . "<br>";
}

$con->close();
```
- Para conectarse con otros datos:
```php
include 'includes/DB/conexion.php';

$connection = new Connection(false); // It's important to not connect by default

$connection->setHost('another_host')
    ->setUser('another_user')
    ->setPass('another_pass')
    ->setDb('another_db')
    ->connect(); // Connect to database

$res = $connection->query('select * from usuario');

while ($row = $res->fetch_object()) {
    echo $row->dni . "\t" . $row->nombre . " " . $row->apellidos . "<br>";
}

$connection->close();
```