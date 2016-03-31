# Alicization

Alicization is an open source project, which aims to integrate the 
different resources in one simple form of a virtual assistant.

Some features:
- Cloud-like system
- Simple customization
- Cross-platform solution
- Local or external access
- Easy-to-learn system
- Interactive interface

> Our main objective - to simplify access to important school 
information: schedule substitutions, events announcements.

More about Alicization project read on our [website][site-url]! 
*(Only RU language)*

### Version

The latest stable version: **0.5.7**

- Download source code of **stable release** you can [here][stable-url].
- Download source code of **latest commit** you can [here][latest-url].

### External software

Alicization uses a number of open source projects to work properly:

* [Apache] - most popular web-server for all platforms
* [MySQL] - most popular DBMS for all platforms
* [XAMPP] - server applications packcage for Windows ОС
* [LAMP] - server applications packcage for Linux ОС
* [Yandex.Weather][weather] - Yandex service to access the meteorological data
* [Yandex.Metrika][metrika] - Yandex service to telemetry data processing
* [jQuery] - most popular JavaScript library
* [GitHub] - our project uses public repositories on GitHub

### Installation

Download and install web-server and DBMS. 

We recommend [XAMPP] **for Windows**.  
And [LAMP] **for Linux**.

After that install [Git][git-ins] and download project source 
**or** download [ZIP archive][stable-zip] from GitHub.
*(The following example of the most recent version)*

```sh
$ cd /your/web-server/directory/htdocs/
$ git clone https://github.com/FreedomBitsTeam/alicization
```

Next, configure your database and system:
- Download [SQL-dump][sql-exm] and import it to your DB
- Add new user and give him all priveleges for `alicization` DB
- Open general config-file `alicization/etc/config.php`
- Change the `$DB['host'], $DB['user'], $DB['pswd']` on yours
- Save all changes and restart server

Ok! Now on `http://localhost/alicization/` available system clone

### License

> We want to make life better, what the hell license?!   
> `-- Mikhail "SnipGhost" Kucherenko, lead programmer`

Feel free to use the project source code, in part
or completely, in your projects, if you specify links
for the project, the source and your products will also
to spread these principles - open source code, free use 
of the product, the presence of links the authors of the 
project Alicization and other open source software.

Use Alicization system for free!    
**OpenSource forever!**

### [Freedom Bits Team][FBT-vk], 2015-2016

###### - Mikhail SnipGhost Kucherenko, lead programmer
###### - Daria Tikhonenkova, chief editor, linguist
###### - Daria Voinova, chief artist, designer
###### - Olga Kabitsyna, education project manager

For questions, contact: snipghost@list.ru

#

[site-url]: <http://alicization.tk>
[stable-url]: <https://github.com/FreedomBitsTeam/alicization/tree/c32cb9fa57a3dd3a0477b38779abb9739a875629>
[latest-url]: <https://github.com/FreedomBitsTeam/alicization>
[stable-zip]: <https://github.com/FreedomBitsTeam/alicization/archive/c32cb9fa57a3dd3a0477b38779abb9739a875629.zip>
[Apache]: <https://httpd.apache.org/>
[MySQL]: <https://www.mysql.com/>
[XAMPP]: <https://www.apachefriends.org/index.html>
[LAMP]: <https://ru.wikipedia.org/wiki/LAMP>
[weather]: <http://weather.yandex.ru/>
[metrika]: <https://metrika.yandex.ru/>
[jQuery]: <http://jquery.com/>
[GitHub]: <https://github.com/>
[git-ins]: <https://git-scm.com/book/ru/v1/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-Git>
[sql-exm]: <https://vk.com/doc130696039_437390236?hash=dabf12051c8814e901&dl=105d6242f052b0c629>
[FBT-vk]: <https://vk.com/freedombits>
