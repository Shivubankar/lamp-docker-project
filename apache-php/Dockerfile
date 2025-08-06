FROM php:7.4-apache

# Install PHP extension for MySQL
RUN docker-php-ext-install mysqli

# Copy your PHP file to Apache's web root
COPY index.php /var/www/html/
