FROM alpine:3.23

LABEL "MAINTAINER"="icaoberg"
LABEL "EMAIL"="icaoberg@psc.edu"
LABEL "SUPPORT"="help@psc.edu"
LABEL "REPOSITORY"="http://github.com/pscedu/singularity-gnuplot"
LABEL "COPYRIGHT"="Copyright © 2021-2026 Pittsburgh Supercomputing Center. All Rights Reserved."
LABEL "VERSION"="6.0.5"

# No Alpine release ships gnuplot 6.0.5, so build it from the official source.
ARG GNUPLOT_VERSION=6.0.5
ARG GNUPLOT_SHA256=73237f37f03306d68bfae133a9a50d5e9341384e198d5ab37eeca9ab534deed8

RUN apk add --no-cache --virtual .build-deps build-base curl scanelf readline-dev gd-dev cairo-dev pango-dev \
    && cd /tmp \
    && curl -fsSL -o gnuplot.tar.gz "https://downloads.sourceforge.net/project/gnuplot/gnuplot/${GNUPLOT_VERSION}/gnuplot-${GNUPLOT_VERSION}.tar.gz" \
    && echo "${GNUPLOT_SHA256}  gnuplot.tar.gz" | sha256sum -c - \
    && tar -xzf gnuplot.tar.gz \
    && cd gnuplot-${GNUPLOT_VERSION} \
    && ./configure --prefix=/usr/local --without-x --without-qt --without-wx --without-lua \
    && make -j"$(nproc)" \
    && make install \
    && cd / && rm -rf /tmp/gnuplot* \
    && runDeps="$(scanelf --needed --nobanner --format '%n#p' --recursive /usr/local | tr ',' '\n' | sort -u | awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }')" \
    && apk add --no-cache --virtual .gnuplot-rundeps $runDeps font-dejavu \
    && apk del .build-deps

CMD ["gnuplot"]
