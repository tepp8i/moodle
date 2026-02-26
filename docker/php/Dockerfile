FROM php:8.3-fpm

# ---- System deps + PHP extensions ----
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        git unzip curl ca-certificates \
        libpq-dev \
        libzip-dev zlib1g-dev \
        libicu-dev \
        libxml2-dev \
        libonig-dev \
        libsodium-dev \
        libpng-dev \
        libjpeg62-turbo-dev \
        libfreetype6-dev \
    ; \
    \
    docker-php-source extract; \
    \
    docker-php-ext-configure gd --with-jpeg --with-freetype; \
    \
    docker-php-ext-install -j"$(nproc)" \
        pdo_pgsql pgsql \
        intl zip \
        gd \
        mbstring \
        xml \
        opcache \
        sodium \
        exif fileinfo \
    ; \
    \
    docker-php-ext-install -j1 dom; \
    \
    mkdir -p /usr/local/include/php/ext/dom; \
    test -f /usr/src/php/ext/dom/dom_ce.h; \
    cp -v /usr/src/php/ext/dom/*.h /usr/local/include/php/ext/dom/; \
    \
    docker-php-ext-install -j1 xmlreader; \
    \
    docker-php-source delete; \
    apt-get purge -y --auto-remove; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# ---- Composer ----
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# ---- App ----
WORKDIR /var/www/html

COPY composer.json composer.lock* ./

RUN set -eux; \
    composer install --no-dev --optimize-autoloader --no-interaction

RUN set -eux; \
    chown -R www-data:www-data /var/www/html

EXPOSE 9000
CMD ["php-fpm"]
