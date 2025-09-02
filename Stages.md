# Jenkins Pipeline – 7 Stages Design

This document outlines my interpretation of the seven stages required in the Jenkins pipeline for SIT753 (Credit Task).  
Each stage highlights its purpose along with an example tool that could be used.

## Stage 1: Build
**Purpose:** Compile and package the source code into a usable build artifact.  
**Tool Example:** Maven for Java projects or npm for Node.js.  
This step ensures the application can be prepared in a consistent, deployable format.

## Stage 2: Unit & Integration Tests
**Purpose:** Validate the smallest parts of the application (unit tests) and confirm that modules interact correctly (integration tests).  
**Tool Example:** JUnit (Java) or Mocha/Jest (JavaScript).  
This stage is key to catching bugs before moving forward.

## Stage 3: Code Analysis
**Purpose:** Review the codebase against coding standards and best practices to maintain quality.  
**Tool Example:** SonarQube, Checkstyle, or ESLint.  
This helps identify issues like poor style, code smells, or maintainability concerns.

## Stage 4: Security Scan
**Purpose:** Detect vulnerabilities in code and dependencies before deployment.  
**Tool Example:** Snyk or OWASP Dependency-Check.  
This step embeds security checks directly into the development pipeline.

## Stage 5: Deploy to Staging
**Purpose:** Push the application into a staging environment that closely mirrors production.  
**Tool Example:** AWS EC2 instance or Docker container.  
This provides a safe environment for realistic testing without affecting live users.

## Stage 6: Integration Tests on Staging
**Purpose:** Run tests on the staging setup to check the full system behaviour under conditions similar to production.  
**Tool Example:** Selenium (for UI testing) or Postman/Newman (for API testing).  
This ensures that the application functions correctly in a production-like environment.

## Stage 7: Deploy to Production
**Purpose:** Release the validated build into the live production environment for end-users.  
**Tool Example:** AWS EC2, Kubernetes, or Docker Swarm.  
This final stage delivers the stable application to real users after all prior checks are passed.
