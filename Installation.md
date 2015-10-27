#  How to Install LOCKSSOMatic

## From Source

**Clone the repository**

`git clone http://github.com/mjordan/lockss-o-matic lom`

**Fetch the dependencies**

`composer install --no-dev -n -o`

**Set file permissions**

Setting the file permissions for a Symfony application depends on your operating system. The [Symfony Book](http://symfony.com/doc/current/book/installation.html#book-installation-permissions) describes several options.

**Update the database schema**

`./app/console doctrine:schema:update --force`

**Add a user**

`./app/console fos:user:create`

**Login & Use the application**

Visit the application's home page and login.