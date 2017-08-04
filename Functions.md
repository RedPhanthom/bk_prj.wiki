## Functions & What they were used for

The different functions that were used with this project are listed here with a brief explanation of what was used for or was planned but never made it into the last stage of the project before I Turned it in. 

```php
function get_book_details($ISBN) {
     if ((!$ISBN) || ($ISBN == '')) {
     return false;
 }
 
 $conn = db_connect();
 $result = $conn->query("SELECT * FROM Books WHERE ISBN = '" . $ISBN . "'");
 
 if (!$result) {
     return false;
 }
     $result = @$result->fetch_assoc();
     return $result;
 }
```