# Contributing

Thank you for your interest in contributing! This document outlines how to get started and what we expect.

## Setting Up the Development Environment

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/PROJECT_NAME.git
   cd PROJECT_NAME
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables (if applicable):
   - Copy `.env.example` to `.env` and fill in required values.

## Running Tests

Run the test suite with:
```bash
npm test
```

For linting and type checking:
```bash
npm run lint
npm run type-check
```

Please ensure all tests pass and type checking succeeds before submitting changes.

## Code Style Guidelines

- Follow the existing code style in the project.
- Use meaningful variable and function names.
- Write clear, concise commit messages (e.g., `feat: add user authentication`, `fix: resolve login issue`).
- Add or update tests for new or changed functionality.
- Keep functions small and focused on a single responsibility.

## Submitting a Pull Request

1. Create a new branch for your feature or fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes, commit them, and push to your fork:
   ```bash
   git commit -m "Descriptive commit message"
   git push origin feature/your-feature-name
   ```

3. Open a pull request from your branch to the main branch of the original repository.

4. Provide a clear description of your changes and reference any related issues.

We’ll review your PR promptly and provide feedback. Thanks for helping improve the project!