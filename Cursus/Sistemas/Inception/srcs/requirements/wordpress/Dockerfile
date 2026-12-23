FROM alpine:3.18

RUN apk update && apk add --no-cache \
	php82 \
	php82-fpm \
	php82-mysqlnd \
	php82-mysqli \
	php82-pdo_mysql \
	php82-mbstring \
	php82-xml \
	php82-gd \
	php82-zip \
	php82-curl \
	php82-phar \
	php82-tokenizer \
	php82-opcache \
	mariadb-client \
	curl \
	tar \
	gzip \
	&& ln -s /usr/bin/php82 /usr/bin/php \
	&& addgroup -S www-data 2>/dev/null || true \
	&& adduser -S www-data -G www-data 2>/dev/null || true

# Fix PHP extension load order: mysqlnd must load BEFORE mysqli and pdo_mysql
# Remove any existing mysql ini files and create a single one with correct order
RUN rm -f /etc/php82/conf.d/*mysql*.ini /etc/php82/conf.d/*mysqli*.ini /etc/php82/conf.d/*pdo_mysql*.ini && \
	printf '; MySQL extensions - load order matters\npriority=10\nextension=mysqlnd\n\npriority=20\nextension=mysqli\n\npriority=20\nextension=pdo_mysql\n' \
	> /etc/php82/conf.d/01-mysql.ini

# Set PHP CLI memory limit to 256M for wp-cli
RUN echo "memory_limit = 256M" > /etc/php82/conf.d/99-memory-limit.ini

# Install WP-CLI
RUN curl -o /usr/local/bin/wp https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar \
	&& chmod +x /usr/local/bin/wp

# Create wordpress directory
RUN mkdir -p /var/www/html

RUN chown -R www-data:www-data /var/www/html

COPY conf/www.conf /etc/php82/php-fpm.d/www.conf
COPY tools/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

WORKDIR /var/www/html

EXPOSE 9000

ENTRYPOINT ["/entrypoint.sh"]
