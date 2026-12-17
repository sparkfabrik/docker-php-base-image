ARG PHPVER=8.5.7-fpm-alpine3.24

FROM golang:1.26-alpine3.24 AS mailhog

# Install mailhog.
ENV MAILHOG_VERSION=1.0.1
RUN apk add git && \
    go install github.com/mailhog/MailHog@v${MAILHOG_VERSION} && \
    mv /go/bin/MailHog /go/mailhog

FROM php:$PHPVER AS dist

# Build target arch passed by BuildKit
ARG TARGETARCH

# Pass inexistent UUID (e.g.: 1001) to enhance the container security
ARG user=root

# Default php configurations values.
ENV PHP_MEMORY_LIMIT=64M
ENV PHP_TIMEZONE=Europe/Rome
ENV PHP_REALPATH_CACHE_SIZE=2M
ENV PHP_UPLOAD_MAX_FILE_SIZE=32M
ENV PHP_POST_MAX_SIZE=32M
ENV PHP_MAX_EXECUTION_TIME=30
ENV BLACKFIRE_HOST=blackfire
ENV BLACKFIRE_PORT=8307
ENV PHP_EXPOSE_PHP=0
ENV PHP_SESSION_UPLOAD_PROGRESS_ENABLED=0

# FPM Configurations.
ENV PHP_FPM_PM_TYPE=dynamic
ENV PHP_FPM_MAX_CHILDREN=5
ENV PHP_FPM_START_SERVERS=2
ENV PHP_FPM_MIN_SPARE_SERVERS=1
ENV PHP_FPM_MAX_SPARE_SERVERS=3
ENV PHP_FPM_PM_STATUS_PATH=/status
ENV PHP_FPM_REQUEST_TERMINATE_TIMEOUT=0
ENV PHP_FPM_REQUEST_SLOWLOG_TIMEOUT=0

ENV XDEBUG_VERSION=3.5.3
ENV MEMCACHE_VERSION=3.4.0
ENV PHPREDIS_VERSION=6.3.0
# pecl.php.net intermittently answers downloads with HTTP 5xx, so retry each
# install with a growing back-off instead of failing the whole build.
RUN pecl_install() { n=0; until pecl install "$@"; do n=$((n + 1)); [ "$n" -ge 5 ] && return 1; sleep $((n * 15)); done; } && \
    export XDEBUG_DEPS="linux-headers" && \
    export PHP_EXTRA_DEPS="libxml2-dev icu-dev libmemcached-dev cyrus-sasl-dev libpng libjpeg-turbo freetype-dev libpng-dev libjpeg-turbo-dev libzip-dev oniguruma-dev libwebp-dev libldap openldap-dev openssl-dev" && \
    apk update && \
    apk add ${PHP_EXTRA_DEPS} ${PHPIZE_DEPS} ${XDEBUG_DEPS} gettext && \
    docker-php-ext-configure gd --with-freetype=/usr/include/ --with-jpeg=/usr/include/ --with-webp=/usr/include && \
    docker-php-ext-configure ldap && \
    export OPENSSL_LIBS="-L/usr -lssl -lcrypto -lz" && export OPENSSL_CFLAGS="-I/usr/include" && \
    if php -r 'exit(version_compare(PHP_VERSION, "8.4", "<") ? 0 : 1);'; then \
        docker-php-ext-configure ftp --with-openssl-dir=/usr/include/; \
    else \
        docker-php-ext-configure ftp --with-ftp-ssl; \
    fi && \
    docker-php-ext-install bcmath gd intl mbstring pcntl pdo pdo_mysql soap zip ldap ftp && \
    pecl_install xdebug-${XDEBUG_VERSION} && \
    pecl_install redis-${PHPREDIS_VERSION} && \
    pecl_install igbinary && \
    pecl_install memcached-${MEMCACHE_VERSION} --disable-memcached-sasl && \
    apk del ${PHPIZE_DEPS} ${XDEBUG_DEPS} && \
    rm -rf /var/cache/apk/*

# Install APCu.
ENV APCU_VERSION=5.1.28
RUN pecl_install() { n=0; until pecl install "$@"; do n=$((n + 1)); [ "$n" -ge 5 ] && return 1; sleep $((n * 15)); done; } && \
    apk add --no-cache --virtual .phpize-deps-configure $PHPIZE_DEPS && \
    pecl_install apcu-${APCU_VERSION} && \
    apk del .phpize-deps-configure

# Install gRPC, shipped disabled: a downstream image turns it on with an ini
# file containing `extension=grpc` (conf/00-grpc.ini holds its settings). Alpine's
# package is built for the same PHP minor and ABI as the official image, so it
# installs in seconds instead of a long pecl compile. apk fails the build if the
# parent image's Alpine has no package for this PHP minor, and the final check
# fails it if the extension cannot load.
RUN phpminor=$(php -r 'echo PHP_MAJOR_VERSION.PHP_MINOR_VERSION;') && \
    apk add --no-cache "php${phpminor}-pecl-grpc" && \
    ln -s "/usr/lib/php${phpminor}/modules/grpc.so" "$(php -r 'echo ini_get("extension_dir");')/grpc.so" && \
    php -d extension=grpc -r 'exit(extension_loaded("grpc") ? 0 : 1);'

# Install blackfire client. Its servers drop connections now and then, so both
# downloads retry, and go to a file because a retry cannot rewind a pipe.
ENV BLACKFIRE_CLIENT_VERSION=2026.11.0
RUN mkdir -p /tmp/blackfire && \
    curl -A "Docker" -fL --retry 5 --retry-all-errors -o /tmp/blackfire.tar.gz https://packages.blackfire.io/binaries/blackfire/${BLACKFIRE_CLIENT_VERSION}/blackfire-linux_${TARGETARCH}.tar.gz && \
    tar zxpf /tmp/blackfire.tar.gz -C /tmp/blackfire && \
    mv /tmp/blackfire/blackfire /usr/bin/blackfire && \
    rm -Rf /tmp/blackfire /tmp/blackfire.tar.gz

# Install blackfire probe.
RUN version=$(php -r "echo PHP_MAJOR_VERSION.PHP_MINOR_VERSION;") \
    && architecture=$(uname -m) \
    && curl -A "Docker" -f --retry 5 --retry-all-errors -o /tmp/blackfire-probe.tar.gz -D - -L -s https://blackfire.io/api/v1/releases/probe/php/alpine/$architecture/$version \
    && mkdir -p /tmp/blackfire \
    && tar zxpf /tmp/blackfire-probe.tar.gz -C /tmp/blackfire \
    && mv /tmp/blackfire/blackfire-*.so $(php -r "echo ini_get ('extension_dir');")/blackfire.so \
    && printf "extension=blackfire.so\nblackfire.agent_socket=tcp://\${BLACKFIRE_HOST}:${BLACKFIRE_PORT}\nblackfire.apm_enabled=\${BLACKFIRE_APM_ENABLED}\n" > $PHP_INI_DIR/conf.d/blackfire.ini \
    && rm -rf /tmp/blackfire /tmp/blackfire-probe.tar.gz

# Copy mailhog from golang image.
COPY --from=mailhog /go/mailhog /usr/local/bin/mailhog
RUN chmod +x /usr/local/bin/mailhog

# Configure entrypoint.
COPY docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

# Configure PHP.
COPY conf/*.ini /usr/local/etc/php/conf.d/
COPY conf.disabled /usr/local/etc/php/conf.disabled
COPY fpm-conf-templates/ /templates/

# Enable OPcache as a Zend extension only when the parent image has not already
# done so. The official php image enables OPcache by default (ships
# docker-php-ext-opcache.ini) since docker-library/php#1587; parents built
# before that, and any without the shared opcache.so, still need the manual
# loader. Keying off the ini file keeps OPcache enabled everywhere while
# avoiding the "Cannot load Zend OPcache - it was already loaded" double-load.
RUN if [ ! -f /usr/local/etc/php/conf.d/docker-php-ext-opcache.ini ] \
        && [ -f "$(php -r 'echo ini_get("extension_dir");')/opcache.so" ]; then \
        echo "zend_extension=opcache.so" > /usr/local/etc/php/conf.d/00-opcache-load.ini; \
    fi

# Make folders writable for the root group
RUN chmod 775 /usr/local/etc/php && \
    chmod 775 /usr/local/etc/php/conf.d && \
    chmod 775 /usr/local/etc/php-fpm.d && \
    chmod 775 /templates

# Go to target user
USER $user

ENTRYPOINT [ "/docker-entrypoint.sh" ]
CMD ["php-fpm"]

FROM dist AS dev

# Build target arch passed by BuildKit
ARG TARGETARCH

# Pass inexistent UUID (e.g.: 1001) to enhance the container security
ARG user=root

ARG COMPOSER_VERSION

USER root

ENV COMPOSER_MEMORY_LIMIT=-1
ENV COMPOSER_HOME=/composer-libs

RUN apk add --no-cache patch rsync git

RUN mkdir $COMPOSER_HOME \
    && chmod -R 775 $COMPOSER_HOME \
    && curl -L -o /usr/local/bin/composer https://github.com/composer/composer/releases/download/${COMPOSER_VERSION}/composer.phar \
    && chmod +x /usr/local/bin/composer \
    && echo "PS1='\[\033[1;36m\]\u\[\033[1;31m\]@\[\033[1;32m\]\h:\[\033[1;35m\]\w\[\033[1;31m\]\$\[\033[0m\] '" >> /etc/profile \
    && echo "export TERM=xterm" >> /etc/profile

# Go to target user
USER $user
