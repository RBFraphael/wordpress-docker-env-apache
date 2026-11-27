# Custom images built on top of the official WordPress ones.
# Add extra PHP extensions here (see "How to install more PHP extensions" in the image docs:
# https://hub.docker.com/_/wordpress). Both targets must get the same extensions, so the
# web server and WP-CLI behave the same way.

# Web server (target: wordpress)
FROM wordpress:php8.5-apache AS wordpress
RUN docker-php-ext-install pdo_mysql

# WP-CLI (target: cli)
FROM wordpress:cli-php8.5 AS cli
# The official CLI image runs as www-data; switch to root only to install the extension
USER root
RUN docker-php-ext-install pdo_mysql
USER www-data
