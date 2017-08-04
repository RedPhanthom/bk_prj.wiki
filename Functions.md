## Functions & What they were used for

The different functions that were used with this project are listed here with a brief explanation of what was used for or was planned but never made it into the last stage of the project before I Turned it in. 

```php
function db_connect() {
    $result = new mysqli('localhost', 'root', 'password', 'bookstore');
    if (!$result) {
        return false;
    }
    $result->autocommit(TRUE);
    return $result;
}
```
> This was created in order to be able to establish a connection to the Local Database that was hosted on a virtual machine installed with PHPMyAdmin and its own parts that came included. This function had all the variables needed to connect hard coded into itself because of not knowing how to read from a file at the time.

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
> This Function would let me access the bookstore database which is based off MySQL and the InnoDB Engine, which would retrieve the details of any specific book based off the ```$ISBN``` Variable that would be passed through when the function would be called from wherever it was placed and return the MySQL result back to wherever it will be stored.

```php
function calculate_price($cart) {
    $Price = 0.0;
    if (is_array($cart)) {
        $conn = db_connect();
        foreach ($cart as $ISBN => $qty) {
            $result = $conn->query("SELECT Price FROM Books WHERE ISBN = '" . $ISBN . "'");
            if ($result) {
                $item = $result->fetch_object();
                $item_price = $item->Price;
                $Price += $item_price * $qty;
            }
        }
    }
    return $Price;
}
```
> The ```$CART``` Variable is passed from wherever it s called from which would pass on through an array of ```$ISBN```s that are collected in there which would then be queried with the DB in order to retrieve the prices of the books to sum up the total cost of the books that were in the cart, it is then returned back to the main variable it is being stored in and displayed afterwards when it is called upon.