# Base: PCD-12480 rebuild on Alpine 3.22, pinned by digest so every build uses
# the same base. Bump it by hand: Dependabot cannot reach the private Artifactory.
FROM artifactory.platform9.horse/docker-local/pf9-py39-baseimg-alpine:alpine3.22-20261216-bf0ddc5@sha256:4cba327e2762067045f56eba051a5c0a0870383ed68dd8bc8389ed18e7843652
LABEL com.platform9.image-type=du
ADD "https://www.random.org/cgi-bin/randbyte?nbytes=10&format=h" skipcache

# The versioned packages are minimum versions for OS packages the base ships with
# known CVEs.
RUN apk update && \
    apk add bash \
     "busybox>=1.37.0-r24" \
     "busybox-binsh>=1.37.0-r24" \
     "sqlite-libs>=3.49.2-r2" \
     "ssl_client>=1.37.0-r24"

RUN apk add pkgconfig
RUN apk add mariadb \
     mariadb-client \
     --no-cache mariadb-dev \
     mariadb-connector-c-dev \
     python3-dev

# need envsubst
RUN apk add gettext

RUN python -m ensurepip --upgrade

WORKDIR /root
COPY etc/ /etc/
COPY mors-sdist.tgz \
     requirements.txt \
     /root/

RUN mkdir -p /root/templates
COPY templates/* /root/templates/

RUN mkdir -p /opt/pf9/pf9-mors/bin/
RUN mkdir -p /var/log/pf9
RUN mkdir -p /etc/pf9
COPY pf9_mors.py /opt/pf9/pf9-mors/bin/pf9_mors.py
COPY mors_manage.py /opt/pf9/pf9-mors/bin/mors_manage.py
COPY migrate.cfg /usr/local/lib/python3.9/site-packages/mors_repo/
COPY init-region .

RUN chmod 755 init-region


RUN pip install mors-sdist.tgz -r requirements.txt \
    && pip check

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
