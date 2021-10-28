After installation try

`sudo mysql -u root -p` tape the password sent from OVH

```
GRANT ALL PRIVILEGES ON *.* TO 'phpmyadmin'@'localhost';
FLUSH PRIVILEGES;
QUIT;
```