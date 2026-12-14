# Build stage: the pf9 python base carries the C toolchain (gcc, musl-dev,
# python3-dev) plus firkinize and supervisor. Compile/install mors and its
# requirements here; only the resulting site-packages and console scripts are
# carried into the runtime image.
ARG PY_BASE=artifactory.platform9.horse/docker-local/pf9-py39-baseimg-alpine:stable
FROM ${PY_BASE} AS build

# mysqlclient builds against the MariaDB connector headers.
RUN apk add --no-cache pkgconfig mariadb-dev mariadb-connector-c-dev

RUN python -m ensurepip --upgrade

COPY mors-sdist.tgz requirements.txt /root/
RUN pip install --no-cache-dir /root/mors-sdist.tgz -r /root/requirements.txt

# Console scripts installed by pip (python shebang); the interpreter itself
# comes from the runtime image.
RUN mkdir -p /out/bin && \
    for f in /usr/local/bin/*; do \
        [ -f "$f" ] && head -n1 "$f" | grep -q '^#!/usr/local/bin/python' && cp -p "$f" /out/bin/; \
    done; \
    rm -f /out/bin/python*-config

# Runtime: python 3.9 with the site-packages built above, bash + envsubst for
# /etc/pf9-mors.sh, and the MariaDB connector library that mysqlclient links.
# No compiler, no MariaDB server/client, no -dev packages.
FROM python:3.9-alpine
LABEL com.platform9.image-type=du

RUN apk add --no-cache bash gettext mariadb-connector-c

# Replace the stock site-packages so the package set matches the build stage
# exactly (no mixed pip/setuptools versions).
RUN rm -rf /usr/local/lib/python3.9/site-packages
COPY --from=build /usr/local/lib/python3.9/site-packages /usr/local/lib/python3.9/site-packages
COPY --from=build /out/bin/ /usr/local/bin/
COPY --from=build /usr/bin/confd /usr/bin/confd

WORKDIR /root
COPY etc/ /etc/

RUN mkdir -p /root/templates
COPY templates/* /root/templates/

RUN mkdir -p /opt/pf9/pf9-mors/bin/ /var/log/pf9 /var/log/confd /etc/pf9
COPY pf9_mors.py /opt/pf9/pf9-mors/bin/pf9_mors.py
COPY mors_manage.py /opt/pf9/pf9-mors/bin/mors_manage.py
COPY migrate.cfg /usr/local/lib/python3.9/site-packages/mors_repo/
COPY init-region .

RUN chmod 755 init-region

EXPOSE 8989
CMD supervisord -c /etc/supervisord.conf

ARG VERSION
LABEL com.platform9.pf9_version=${VERSION}
ARG BUILD_ID
LABEL com.platform9.build=${BUILD_ID}
LABEL com.platform9.version="${VERSION}-${BUILD_ID}"
ARG BRANCH
LABEL com.platform9.branch=${BRANCH}
ARG APP_METADATA
LABEL com.platform9.app_metadata=${APP_METADATA}
