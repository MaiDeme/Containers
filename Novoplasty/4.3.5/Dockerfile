FROM perl:5.32-slim
LABEL maintainer="Maiwen Demeulle"

RUN apt-get update --fix-missing \
    && apt-get install -y --no-install-recommends wget gzip zlib1g zlib1g-dev ca-certificates \
    && wget -O /opt/NOVOPlasty4.3.5.tar.gz https://github.com/ndierckx/NOVOPlasty/archive/refs/tags/NOVOPlasty4.3.5.tar.gz \
    && tar -xzf /opt/NOVOPlasty4.3.5.tar.gz -C /opt/ \
    && ls /opt/ \
    && mv /opt/NOVOPlasty-NOVOPlasty4.3.5 /opt/NOVOPlasty \
    && sed -i 's/\r$//' /opt/NOVOPlasty/NOVOPlasty4.3.5.pl \
    && ln -s /opt/NOVOPlasty/NOVOPlasty4.3.5.pl /usr/local/bin/novoplasty \
    && chmod +x /opt/NOVOPlasty/NOVOPlasty4.3.5.pl \
    && rm -rf /opt/NOVOPlasty4.3.5.tar.gz \
    && apt-get remove -y wget zlib1g-dev \
    && apt-get autoremove -y \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/usr/local/bin/novoplasty"]