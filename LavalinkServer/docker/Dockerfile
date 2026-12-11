FROM eclipse-temurin:17-jre-jammy

# webrtc-java native library runtime dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libpulse0 libasound2 libx11-6 libxext6 libxcomposite1 libxdamage1 libxfixes3 \
        libxrender1 libxrandr2 libxtst6 libxi6 libgbm1 libdrm2 && \
    rm -rf /var/lib/apt/lists/*

# Run as non-root user
RUN groupadd -g 322 lavalink && \
    useradd -r -u 322 -g lavalink lavalink

WORKDIR /opt/Lavalink

RUN chown -R lavalink:lavalink /opt/Lavalink

USER lavalink

COPY LavalinkServer/build/libs/Lavalink.jar Lavalink.jar

ENTRYPOINT ["java", "-Djdk.tls.client.protocols=TLSv1.1,TLSv1.2", "-Xmx4G", "-jar", "Lavalink.jar"]
