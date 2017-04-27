# PHP PDO Extension

```php
$db = new PDO(
        'mysql:host=127.0.0.1;dbname=database;charset=utf8',
        'username',
        'password',
        array(
            PDO::ATTR_EMULATE_PREPARES => false,            //turn off prepare emulation mode
            PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION     //when error, cause exception, other options={PDO::ERRMODE_SILENT, PDO::ERRMODE_WARNING}
        ));
try{
    // --- bind #1 (easy) --- //
    $sql = "select * from books where title like ? limit 10";
    $stmt = $db->prepare($sql);
    $stmt->execute( array( $query ) );

    // --- bind #2 --- //
    $sql = "select * from books where title like ? limit 10";
    $stmt = $db->prepare($sql);
    $stmt->bindValue(1, $query, PDO::PARAM_STR);
    $stmt->execute();

    // --- bind #3 --- //
    $sql = "select * from books where title like :q limit 10";
    $stmt = $db->prepare($sql);
    $stmt->execute( array( ':q' => $query ) );

    // --- bind #4 --- //
    $sql = "select * from books where title like :q limit 10";
    $stmt = $db->prepare($sql);
    $stmt->bindValue( array( ':q' => $query ) );
    $stmt->execute();

    // --- bind #5 --- //
    $sql = "select * from books where title like :q limit 10";
    $stmt = $db->prepare($sql);
    $stmt->bindValue(':q', $query, PDO::PARAM_STR);
    $stmt->execute();

    // --- fetch #1 --- //
    $rows = $stmt->fetchAll(PDO::FETCH_ASSOC);		//option FETCH_NUM, FETCH_ASSOC, FETCH_BOTH, FETCH_LAZY, FETCH_OBJ

    // --- fetch #2 --- //
    while($row = $stmt->fetch(PDO::FETCH_ASSOC)){	//option FETCH_NUM, FETCH_ASSOC, FETCH_BOTH, FETCH_LAZY, FETCH_OBJ
    	...
    }

}catch (PDOException $ex){
    die('Error '.$ex->getMessage());
}
```