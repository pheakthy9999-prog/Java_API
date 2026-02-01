# ---------- build stage (JDK 21) ----------
    FROM eclipse-temurin:21-jdk AS build
    WORKDIR /app
    
    COPY . .
    
    # Ensure wrapper is executable (common issue on Linux)
    RUN chmod +x ./gradlew
    
    # Build the bootJar
    RUN ./gradlew clean bootJar -x test
    
    # ---------- runtime stage (JRE 21) ----------
    FROM eclipse-temurin:21-jre
    WORKDIR /app
    
    COPY --from=build /app/build/libs/*.jar app.jar
    
    EXPOSE 8080
    ENTRYPOINT ["java","-jar","/app/app.jar"]
    