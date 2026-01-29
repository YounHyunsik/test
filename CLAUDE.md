# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
./gradlew build          # Build the project
./gradlew bootRun        # Run the application
./gradlew test           # Run all tests
./gradlew test --tests "com.example.demo.DemoApplicationTests"  # Run a single test class
./gradlew clean build    # Clean and rebuild
```

## Architecture

This is a Spring Boot 4.0.2 web application using Java 17, packaged as a WAR file for deployment to external servlet containers.

- **DemoApplication**: Main entry point with `@SpringBootApplication`
- **ServletInitializer**: Extends `SpringBootServletInitializer` for WAR deployment to external Tomcat servers
- **Configuration**: `src/main/resources/application.properties`

The project uses `spring-boot-starter-webmvc` for web functionality with Tomcat as a provided runtime dependency.
