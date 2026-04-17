# Test Coverage

## Testing Frameworks

### JUnit 5
- Used for unit testing of all classes
- Each new or modified class has corresponding unit tests

### Cucumber (BDD)
- Used for behaviour-driven testing
- Feature files describe user-observable functionality
- Step definitions map Gherkin scenarios to Java code

## Current Coverage (JaCoCo)

| Package | Instruction Coverage | Branch Coverage |
|---------|---------------------|-----------------|
| calculator | 82% | 73% |
| calculator.controller | 88% | 77% |
| calculator.parser | 97% | 97% |
| calculator.converter| 90% | 72% |
| visitor | 99% | 87% |
| **Total** | **84%** | **74%** |

Overall coverage badges (visible in README) (badges not working yet):
- Line coverage: **90.6%**
- Branch coverage: **92.5%**

## How Coverage is Maintained
- JaCoCo runs automatically on every commit via GitHub Actions
- Coverage badges are generated and displayed in the README
- Every new feature must include unit tests and BDD scenarios