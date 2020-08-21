I use XAMPP to develop Hashtag and YouPHPTube btw, so to make sure that things are working with PHP short tags, go to php.ini and make that option On

Then I had to change the virtualhost entry to point to my GitHub folder and the restarted project with Require all granted instead og all allowed

```
<VirtualHost *:80>
    ServerAdmin boudeffa@gmail.com
    DocumentRoot "C:\Users\admin\Documents\GitHub\hashtag"
    ServerName hashtag
    <Directory "C:\Users\admin\Documents\GitHub\hashtag">
      AllowOverride all
      Require all granted
    </Directory>
    ##ErrorLog "logs/dummy-host2.example.com-error.log"
    ##CustomLog "logs/dummy-host2.example.com-access.log" common
</VirtualHost>
```

Don't miss to add the servername entry in the hosts file under c:/windows/system32/drivers/etc/hosts

Then just open your browser and type http://servername

I wonder to use HHVM + NginX particulary with Hashtag and Dico2Rue but it's another story