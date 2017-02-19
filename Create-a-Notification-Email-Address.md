Prometheus can send you a notification in case there is an intruder or anything.
As there there isn't a Prometheus app yet, we advice you to create a specific email adress.

This how to do : 
Go on : https://gmail.com
Create a new email address and then create a new php file on your web server : 
```
sudo nano /var/www/testmail.php
```
and write : 
```
<?php mail("<your_gmail_address>", "TEST 1", "Testing mail function.");
```
Most of the time, this email goes in the spams directory of gmail.
On gmail.com click on the down carret. 
You will be able to creat a new filter. Just fill it like this : 
