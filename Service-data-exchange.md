For the communication with the Service, the interface uses 2 ways:

1. Exernal GET query (encrypted)
1. External GET query (double-side encrypted)

## Queries script story
![Service exchange schema](https://cloud.githubusercontent.com/assets/746559/7790108/b8240ff6-027a-11e5-9bb9-a57d35603a86.png)

<!-- When a script wants to ask some data to the Service, an encrypted GET requests starts and point to a local `API/index.php` script.<br />
The `API/index.php` script parse the request and redirect it to the `common/include/funcs/_ajax/_decrypt.php`, which has the task to decrypt the core of the query.<br />
At this point the `_decrypt.php` script switch and forward the decrypted request to the class script `common/include/classes/Service_exchange.php`, which ... -->
_(The content must be created)_