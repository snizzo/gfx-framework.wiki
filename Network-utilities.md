GFX permits also to interact with other APIs and websites through **ENetworkSocket** that is an object that makes http requests with get and post data to the specified address.

-----
```php
$s = new ENetworkSocket("http://localhost");
$c = $s->get("index.php");
```
This will set content of **$c** to the content of *http://localhost/index.php* performing a get request.

-----
```php
$postdata = array(
			"name"    => "john",
			"surname" => "smith"
			)
	
$s = new ENetworkSocket("http://localhost");
$s->set_post_data($postdata);
$c = $s->post("index.php");
```

This will set content of $c to the content of *http://localhost/index.php* performing a post request and
sending **$postdata** as **$_POST** value.
