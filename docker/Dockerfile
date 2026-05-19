FROM gcc:12-bookworm AS builder

ARG STRINGTIE_VERSION=3.0.3
ARG STRINGTIE_ARCHIVE=stringtie-3.0.3.offline.tar.gz
ARG STRINGTIE_SHA256=884bc6523c4af0d7b05518db5bbcf38e39d1804be9b3f8ee01d7078712b1262a

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    command -v bash; \
    command -v curl; \
    command -v g++; \
    command -v gcc; \
    command -v make; \
    command -v tar; \
    command -v gzip; \
    test -r /usr/include/zlib.h

WORKDIR /tmp/build

RUN set -eux; \
    curl \
      --fail \
      --location \
      --show-error \
      --connect-timeout 30 \
      --retry 5 \
      --retry-delay 5 \
      --retry-all-errors \
      -o "${STRINGTIE_ARCHIVE}" \
      "https://github.com/gpertea/stringtie/releases/download/v${STRINGTIE_VERSION}/${STRINGTIE_ARCHIVE}"; \
    echo "${STRINGTIE_SHA256}  ${STRINGTIE_ARCHIVE}" | sha256sum -c -; \
    mkdir -p /tmp/build/stringtie; \
    tar -xzf "${STRINGTIE_ARCHIVE}" -C /tmp/build/stringtie --strip-components=1

WORKDIR /tmp/build/stringtie

RUN set -eux; \
    make -j"$(nproc)" release; \
    ./stringtie --version | grep -Fx "${STRINGTIE_VERSION}" >/dev/null; \
    ./stringtie -h 2>&1 | grep -F "Assemble RNA-Seq alignments into potential transcripts." >/dev/null; \
    cd tests; \
    ../stringtie -o /tmp/short_reads.out.gtf short_reads.bam; \
    test -s /tmp/short_reads.out.gtf; \
    grep -F "transcript" /tmp/short_reads.out.gtf >/dev/null; \
    ../stringtie -L -G human-chr19_P.gff -o /tmp/long_reads_guided.out.gtf long_reads.bam; \
    test -s /tmp/long_reads_guided.out.gtf; \
    grep -F "reference_id" /tmp/long_reads_guided.out.gtf >/dev/null; \
    ../stringtie --mix -G mix_guides.gff -o /tmp/mix_reads_guided.out.gtf mix_short.bam mix_long.bam; \
    test -s /tmp/mix_reads_guided.out.gtf; \
    grep -F "transcript" /tmp/mix_reads_guided.out.gtf >/dev/null; \
    ../stringtie --merge -o /tmp/merged.gtf short_reads.out_expected.gtf long_reads.out_expected.gtf; \
    test -s /tmp/merged.gtf; \
    grep -F "transcript" /tmp/merged.gtf >/dev/null; \
    cd /tmp/build/stringtie; \
    install -d /opt/stringtie/bin /opt/stringtie/doc /opt/stringtie/tests; \
    install -m 0755 stringtie /opt/stringtie/bin/stringtie; \
    install -m 0755 prepDE.py3 /opt/stringtie/bin/prepDE.py3; \
    ln -s prepDE.py3 /opt/stringtie/bin/prepDE.py; \
    install -m 0755 run_tests.sh /opt/stringtie/run_tests.sh; \
    cp -a tests/. /opt/stringtie/tests/; \
    install -m 0644 README.md LICENSE /opt/stringtie/doc/; \
    printf '%s\n' "${STRINGTIE_VERSION}" > /opt/stringtie/VERSION

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG STRINGTIE_VERSION=3.0.3
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            diffutils \
            libstdc++6 \
            python3 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/stringtie /opt/stringtie

ENV PATH=/opt/stringtie/bin:${PATH}

RUN set -eux; \
    test "$(cat /opt/stringtie/VERSION)" = "${STRINGTIE_VERSION}"; \
    stringtie --version | grep -Fx "${STRINGTIE_VERSION}" >/dev/null; \
    stringtie -h 2>&1 | grep -F "Assemble RNA-Seq alignments into potential transcripts." >/dev/null; \
    prepDE.py3 -h 2>&1 | grep -F "Generates two CSV files" >/dev/null; \
    prepDE.py -h 2>&1 | grep -F "Generates two CSV files" >/dev/null; \
    python3 --version >/dev/null; \
    ldd "$(command -v stringtie)" | grep -F "libz" >/dev/null; \
    cd /opt/stringtie/tests; \
    stringtie -o /tmp/taf-stringtie-check.gtf short_reads.bam; \
    test -s /tmp/taf-stringtie-check.gtf; \
    grep -F "transcript" /tmp/taf-stringtie-check.gtf >/dev/null; \
    rm -f /tmp/taf-stringtie-check.gtf

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=stringtie
