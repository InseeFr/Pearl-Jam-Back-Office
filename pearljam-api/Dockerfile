FROM eclipse-temurin:25.0.5.1_2-jre-jammy@sha256:61902da0fe68cdaaf5f17c467b2caefad3fe5c82c8de7bc5a994b6d3cb32c9d0

WORKDIR /opt/app

COPY ./target/*.jar /opt/app/app.jar

RUN groupadd -g 1000 tomcatgroup && \
    useradd -u 1000 -g tomcatgroup -s /usr/sbin/nologin -m tomcatuser && \
    chown -R 1000:1000 /opt/app

USER 1000

ENTRYPOINT ["java", "-jar", "/opt/app/app.jar"]