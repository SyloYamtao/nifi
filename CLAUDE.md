# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Apache NiFi is a powerful data processing and distribution system with a browser-based user interface for designing, controlling, and monitoring data flows. This is a multi-module Maven project with Java 21 as the primary language and Angular for the frontend.

## Build Commands

### Basic Build
```bash
./mvnw install -T1C
```

### Build with Code Compliance Checks
```bash
./mvnw install -T1C -P contrib-check
```

### Build Only Application Binaries
```bash
./mvnw install -T1C -am -pl :nifi-assembly
```

### Frontend Development
```bash
cd nifi-frontend/src/main/frontend
npm ci --ignore-scripts
npm run build
npm run test
npm run start  # Development server
```

## Testing

### Unit Tests
```bash
./mvnw test
```

### Integration Tests
```bash
./mvnw test -P integration-tests
```

### Code Quality Checks
```bash
./mvnw checkstyle:check
./mvnw pmd:check
```

## Running NiFi

After building, the distribution is located in:
```bash
cd nifi-assembly/target/nifi-*-bin/nifi-*/
./bin/nifi.sh start
```

Access the UI at https://localhost:8443/nifi with generated credentials found in `logs/nifi-app.log`.

## Architecture Overview

### Core Modules

- **nifi-framework-bundle**: Core NiFi framework containing the runtime engine, web UI, and core services
- **nifi-frontend**: Angular-based web UI built with Nx workspace and Angular Material
- **nifi-extension-bundles**: Processor implementations and extension points
- **nifi-registry**: Flow versioning and registry services
- **minifi**: Lightweight NiFi agent for edge computing
- **c2**: Command and Control protocol for managing MiNiFi agents
- **nifi-assembly**: Final distribution packaging

### Key Technologies

- **Backend**: Java 21, Spring Framework, Jetty, JAX-RS
- **Frontend**: Angular 19, Angular Material, NgRx, TypeScript
- **Build**: Maven with NAR (NiFi Archive) packaging for extensions
- **Testing**: JUnit 5, Mockito, Jest (frontend)

### Extension System

NiFi uses NAR (NiFi Archive) files for packaging extensions. The `nifi-nar-maven-plugin` creates these archives containing:
- Processors (data transformation components)
- Controller Services (shared services)
- Reporting Tasks (monitoring and reporting)
- FlowFile Repositories (data storage)

### Frontend Architecture

The frontend is a modern Angular application using:
- Nx workspace for monorepo management
- NgRx for state management
- Angular Material for UI components
- CodeMirror for code editing
- D3.js for flow visualization

## Development Guidelines

### Code Style
- Checkstyle configuration: `checkstyle.xml`
- PMD rules: `pmd-ruleset.xml`
- Use Java 21 features where appropriate
- Follow existing patterns in the codebase

### NAR Development
- Extensions must be packaged as NAR files
- Use `@CapabilityDescription` and `@Tags` annotations
- Implement proper lifecycle methods
- Include comprehensive unit tests

### Frontend Development
- Use Angular CLI commands via `nx`
- Follow Angular style guide
- Use Material Design components
- Implement proper error handling and loading states

## Common Development Workflows

### Adding a New Processor
1. Create processor class extending `AbstractProcessor`
2. Add processor module to appropriate extension bundle
3. Update bundle's NAR dependencies
4. Add comprehensive tests
5. Update documentation

### Frontend Changes
1. Navigate to `nifi-frontend/src/main/frontend`
2. Use `npm run start` for development
3. Run tests with `npm run test`
4. Build with `npm run build`

### System Integration
- The frontend communicates with backend via REST APIs
- Flow definitions are stored as JSON
- Extensions are loaded dynamically via class loading