# PHP MySQLi Extension

## Procedural style
```php
$db = mysqli_connect('127.0.0.1', 'username', 'password', 'database'); 	//host:port, user, pass, db
if(mysqli_connect_errno()){
    die("Connection failed ". mysqli_connect_error());
}

$sql = "select * from books where title like ? limit 10";
$stmt = mysqli_prepare($db, $sql)
if($stmt === false){
    die('sql error '. mysqli_error($db));
}
mysqli_stmt_bind_param($stmt, 's', $query); //note: i=int, d=double, s=string, b=Blob
mysqli_stmt_execute($stmt);
$result = mysqli_stmt_get_result($stmt);
while($row = mysqli_fetch_array($result,MYSQLI_NUM)){ //optional MYSQLI_ASSOC, MYSQLI_NUM, or MYSQLI_BOTH
	//...
}
mysqli_stmt_close($stmt);
mysqli_close($db);
```

## Object style
```php
$db = new mysqli('127.0.0.1', 'username', 'password', 'database'); //host:port, user, pass, db
if($db->connect_error){
    die("Connection failed ". $db->connect_error);
}
$sql = "select * from books where title like ? limit 10";
$stmt = $db->prepare($sql);
if($stmt===false){
    die('sql error '.$db->error);
}
$stmt->bind_param('s', $query);
$stmt->execute();
$result = $stmt->get_result();
while($row = $result->fetch_array(MYSQLI_NUM)){		//optional MYSQLI_ASSOC, MYSQLI_NUM, or MYSQLI_BOTH
	//...
}
$stmt->close();
$db->close();
```