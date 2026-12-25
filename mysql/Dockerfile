FROM mysql:8.0
ENV MYSQL_ALLOW_EMPTY_PASSWORD=yes \
    MYSQL_DATABASE=cities \
    MYSQL_USER=shipping \
    MYSQL_PASSWORD=RoboShop@1

COPY scripts/schema.sql /docker-entrypoint-initdb.d/01-schema.sql
COPY scripts/master-data.sql /docker-entrypoint-initdb.d/02-master-data.sql
COPY scripts/app-user.sql /docker-entrypoint-initdb.d/03-app-user.sql