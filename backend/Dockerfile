FROM maven:3.9-eclipse-temurin-25-alpine AS build

WORKDIR /app
RUN addgroup -S -g 10001 build \
    && adduser -S -D -u 10001 -G build build \
    && mkdir -p /home/build \
    && chown -R build:build /app /home/build
USER build:build

COPY --chown=build:build pom.xml ./
RUN mvn -B dependency:go-offline

COPY --chown=build:build src ./src
RUN mvn -B package \
    && jar_file="$(find target -maxdepth 1 -type f -name '*.jar' ! -name '*.original' -print -quit)" \
    && test -n "$jar_file" \
    && cp "$jar_file" /app/app.jar

FROM eclipse-temurin:25-jre-alpine AS runtime

WORKDIR /app
USER root
RUN addgroup -S -g 10001 spring \
    && adduser -S -D -H -u 10001 -G spring spring
COPY --from=build --chown=spring:spring /app/app.jar /app/app.jar

USER spring:spring
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "/app/app.jar"]

HEALTHCHECK --interval=10s --timeout=5s --start-period=40s --retries=10 \
    CMD wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1
