FROM debian:bullseye

RUN apt update && \
    apt install -y mariadb-server

COPY ./conf/mariadb.cnf /etc/mysql/my.cnf
COPY ./tools/create_db.sh ./create_db.sh

RUN chmod +x /create_db.sh

RUN chown -R 101:101 /var/lib/mysql

ENTRYPOINT ["/create_db.sh"]
