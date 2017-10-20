- Example how to use:
```php
require_once 'includes/DB/Connection.php';

$connection = new Connection();

$res = $connection->query('select * from usuario');

while ($row = $res->fetch_object()) {
    echo $row->dni . "\t" . $row->nombre . " " . $row->apellidos . "<br>";
}

$connection->close();
```
- If you want to connect with another database, you can use this:
```php
include 'includes/DB/Connection.php';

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