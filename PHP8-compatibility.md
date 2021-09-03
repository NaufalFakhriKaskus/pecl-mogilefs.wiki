## Compiling Error
- PHP 8 has internal changes in TSRM, some are removed. [PHP8 Internal Changes](https://github.com/php/php-src/blob/PHP-8.0/UPGRADING.INTERNALS)
- Arginfo now mandatory. There are missing arginfo for MogileFs. [Mandatory Arginfo](https://github.com/php/php-src/blob/PHP-8.0/UPGRADING.INTERNALS#L113)

## Fixes
- Delete all removed TSRM. [Removed TSRM](https://github.com/php/php-src/blob/PHP-8.0/UPGRADING.INTERNALS#L50)
- [How to generate arginfo](#generate-arginfo)

### Generate arginfo
- Generate file similar to interface of class. In this case for MogileFs class. Look at [skeleton stub](https://github.com/php/php-src/blob/master/ext/skeleton/skeleton.stub.php) >> this file already generated here, check `mogilefs.stub.php`
- In this directory, run `php ./build/gen_stub.php mogilefs.stub.php`. This will generate `mogilefs_arginfo.h`.
- Copy result inside `mogilefs_arginfo.h` into `mogilefs.c`. Replace section indicate arginfo (usually at the top).
- Bind the defined constant (from `mogilefs_arginfo.h`) into equivalent method such as `PHP_ME(MogileFs, isConnected,		arginfo_MogileFs_isConnected,		ZEND_ACC_PUBLIC)`
- Finish, try to [compile mogilefs](#compile-mogilefs)

### Compile MogileFS
```
phpize
./configure
make clean
make install
```

## Integrate with PHP8 docker
- Add config for dockerfile
```
RUN git clone https://github.com/NaufalFakhriKaskus/pecl-mogilefs.git \
&& cd pecl-mogilefs \
&& phpize \
&& ./configure \
&& make install \
&& docker-php-ext-enable mogilefs \
&& cd .. && rm -rf pecl-mogilefs
```
- Run `docker-compose up -d`

## Read
- [PHP src](https://github.com/php/php-src)
- [What the heck is TSRMLS_CC, anyway?](http://blog.golemon.com/2006/06/what-heck-is-tsrmlscc-anyway.html)
- [Hub docker](https://hub.docker.com/)
- For debuging seg error `php -d xdebug.mode=trace -d xdebug.start_with_request=yes. -d xdebug.output_dir=mytracedir/ myscript.php`
- [PHP gen_stub](https://github.com/php/php-src/blob/master/build/gen_stub.php)
