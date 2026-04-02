# Quality Analysis

## Static Analysis Tools

### IntelliJ IDEA Inspections
- Used locally during development
- Detects code smells, warnings and bad practices in real-time

## Dynamic Analysis Tools

### JaCoCo (Java Code Coverage)
- Automatically generates test coverage reports after each build
- Reports available in `target/site/jacoco/`
- Integrated with GitHub Actions CI/CD pipeline
- Badge generated automatically showing coverage percentage

## Dependency Analysis

### Dependabot
- Automatically creates pull requests to update Maven dependencies
- Runs weekly checks on the repository

## CI/CD Pipeline
GitHub Actions workflow (`maven.yml`) triggers on every push and pull request to `master` and `develop` branches.

Pipeline steps:
1. Checkout repository
2. Set up Java 25
3. Build and run all tests with Maven (`mvn verify`)
4. Publish test report
5. Generate JaCoCo coverage badge
6. Log coverage percentage