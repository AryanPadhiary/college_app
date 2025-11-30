# Testing Guide
## College Management App

## Overview

This guide explains how to run and maintain tests for the College Management App.

## Prerequisites

- Flutter SDK installed
- Dependencies installed (`flutter pub get`)

## Running Tests

### Run All Tests
```bash
flutter test
```

### Run Specific Test File
```bash
flutter test test/services/auth_service_test.dart
```

### Run Tests with Coverage
```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

### Run Tests in Watch Mode
```bash
flutter test --watch
```

## Test Structure

### Unit Tests
Located in `test/` directory:
- **Services**: Business logic tests
- **Providers**: State management tests
- **Models**: Data model tests

### Test Naming Convention
- Test files: `*_test.dart`
- Test groups: `group('Feature Name', () { ... })`
- Test cases: `test('should do something', () { ... })`

## Writing Tests

### Example Test Structure

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:college_management_app/services/auth_service.dart';

void main() {
  late AuthService authService;

  setUp(() async {
    // Setup before each test
    authService = AuthService();
  });

  tearDown(() async {
    // Cleanup after each test
  });

  group('AuthService Tests', () {
    test('login with valid credentials returns true', () async {
      // Arrange
      final userId = '2024CS001';
      final password = 'password123';

      // Act
      final result = await authService.login(userId, password);

      // Assert
      expect(result, isTrue);
    });
  });
}
```

## Test Best Practices

1. **Arrange-Act-Assert Pattern**
   - Arrange: Set up test data
   - Act: Execute the code being tested
   - Assert: Verify the results

2. **Test Isolation**
   - Each test should be independent
   - Clean up after each test
   - Use `setUp` and `tearDown`

3. **Descriptive Names**
   - Test names should describe what is being tested
   - Include expected behavior in name

4. **Test One Thing**
   - Each test should verify one behavior
   - Avoid testing multiple things in one test

5. **Use Mocks**
   - Mock external dependencies
   - Use `SharedPreferences.setMockInitialValues({})` for storage

## Common Test Patterns

### Testing Async Code
```dart
test('async operation', () async {
  final result = await someAsyncFunction();
  expect(result, isNotNull);
});
```

### Testing Exceptions
```dart
test('throws exception on invalid input', () {
  expect(() => functionWithError(), throwsException);
});
```

### Testing Collections
```dart
test('list contains items', () {
  final list = [1, 2, 3];
  expect(list, contains(2));
  expect(list.length, 3);
});
```

## Debugging Tests

### Run Single Test
```bash
flutter test test/services/auth_service_test.dart --name "login with valid credentials"
```

### Print Debug Output
```dart
test('debug test', () {
  print('Debug message');
  // Test code
});
```

### Use Debugger
- Set breakpoints in test files
- Run in debug mode from IDE

## Test Coverage

### Generate Coverage Report
```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
```

### View Coverage
Open `coverage/html/index.html` in browser

### Coverage Goals
- Aim for >80% code coverage
- Focus on critical paths
- Don't sacrifice quality for coverage

## CI/CD Integration

### GitHub Actions Example
```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.0.0'
      - run: flutter pub get
      - run: flutter test
```

## Troubleshooting

### Tests Failing
1. Check error messages
2. Verify test data setup
3. Check for async/await issues
4. Verify mock data

### Tests Not Running
1. Check file naming (`*_test.dart`)
2. Verify imports
3. Check for syntax errors
4. Run `flutter clean` and retry

### Flaky Tests
1. Check for timing issues
2. Verify test isolation
3. Check for shared state
4. Review async operations

## Resources

- [Flutter Testing Documentation](https://docs.flutter.dev/testing)
- [Dart Testing Guide](https://dart.dev/guides/testing)
- [Test Package Documentation](https://pub.dev/packages/test)

