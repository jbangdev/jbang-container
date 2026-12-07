# Generated with JReleaser 1.28.0-SNAPSHOT at 2026-12-07T19:52:38.221099053Z
FROM eclipse-temurin:11

LABEL "org.opencontainers.image.title"="jbang-java-11"
LABEL "org.opencontainers.image.description"="Unleash the power of Java"
LABEL "org.opencontainers.image.url"="https://jbang.dev"
LABEL "org.opencontainers.image.licenses"="MIT"
LABEL "org.opencontainers.image.version"="0.145.0"
LABEL "org.opencontainers.image.revision"="e819c4e6adaa385381026d72c054af5d337cdcc4"
LABEL "org.opencontainers.image.source"="https://github.com/jbangdev/jbang-container"
LABEL org.opencontainers.image.source=https://github.com/jbangdev/jbang-container


COPY assembly/ /

## mkdir of .userPrefs is to fix https://github.com/jbangdev/jbang/issues/1831
RUN jar xf jbang-0.145.0.zip && \
    rm jbang-0.145.0.zip && \
    chmod +x jbang-0.145.0/bin/jbang && \
    mkdir -p $HOME/.java/.userPrefs

    

VOLUME /workspace
ADD ./entrypoint /bin/entrypoint

ENV PATH="${PATH}:/jbang-0.145.0/bin"

ENTRYPOINT ["entrypoint"]
