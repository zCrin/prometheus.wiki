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

You will be able to create a new filter. Only fill the from input with : emergency@prometheus.com

Then click on "Create a filter with this search".

Check the option "Star It",  "Never send it to Spam", "Always mark it as important" and create filter.

Then you can add this email address on your smartphone to receive Prometheus' Notifications.

