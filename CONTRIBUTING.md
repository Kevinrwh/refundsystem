# Contributing to Refund System

Thank you for your interest in contributing to the Refund System! This document provides guidelines and information for contributors.

## 🚀 Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/your-username/refundsystem.git
   cd refundsystem
   ```
3. **Add the upstream repository**:
   ```bash
   git remote add upstream https://github.com/kevin/refundsystem.git
   ```

## 🔧 Development Setup

### Prerequisites
- Java 21 or higher
- Maven 3.6 or higher
- Git

### Setup Steps
1. **Build the project**:
   ```bash
   ./mvnw clean install
   ```

2. **Run tests**:
   ```bash
   ./mvnw test
   ```

3. **Start the application**:
   ```bash
   ./mvnw spring-boot:run
   ```

## 📝 Code Style Guidelines

### Java Code Style
- Follow Java naming conventions
- Use meaningful variable and method names
- Add Javadoc comments for public methods and classes
- Keep methods small and focused
- Use proper exception handling

### Spring Boot Best Practices
- Use `@RestController` for REST endpoints
- Use `@Service` for business logic
- Use `@Repository` for data access
- Use `@Entity` for JPA entities
- Follow dependency injection principles

### Code Formatting
- Use consistent indentation (4 spaces)
- Keep line length under 120 characters
- Add blank lines between logical sections

## 🧪 Testing Guidelines

### Unit Tests
- Write unit tests for all business logic
- Aim for high test coverage
- Use descriptive test method names
- Follow the AAA pattern (Arrange, Act, Assert)

### Integration Tests
- Test API endpoints with `@SpringBootTest`
- Use `@TestPropertySource` for test-specific configuration
- Mock external dependencies

### Test Naming Convention
```java
@Test
void shouldReturnRefundWhenValidRequestProvided() {
    // Test implementation
}
```

## 📋 Pull Request Process

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**:
   - Write clean, well-documented code
   - Add tests for new functionality
   - Update documentation if needed

3. **Commit your changes**:
   ```bash
   git add .
   git commit -m "feat: add refund processing logic"
   ```

4. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create a Pull Request**:
   - Provide a clear description of changes
   - Reference any related issues
   - Ensure all tests pass

## 📝 Commit Message Convention

Use conventional commit messages:

- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, etc.)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Examples:
```
feat: add refund validation logic
fix: resolve database connection issue
docs: update API documentation
test: add unit tests for refund service
```

## 🐛 Reporting Issues

When reporting issues, please include:

1. **Clear description** of the problem
2. **Steps to reproduce** the issue
3. **Expected behavior** vs actual behavior
4. **Environment details** (Java version, OS, etc.)
5. **Screenshots** if applicable

## 💡 Feature Requests

For feature requests, please:

1. **Check existing issues** to avoid duplicates
2. **Provide clear use case** and motivation
3. **Describe expected behavior**
4. **Consider implementation complexity**

## 📞 Getting Help

- **GitHub Issues**: For bugs and feature requests
- **Discussions**: For general questions and ideas
- **Pull Requests**: For code contributions

## 🏷️ Release Process

Releases are managed by maintainers. When contributing:

1. Ensure your code is production-ready
2. Update version numbers if needed
3. Update CHANGELOG.md
4. Ensure all tests pass

## 📄 License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to the Refund System! 🎉
