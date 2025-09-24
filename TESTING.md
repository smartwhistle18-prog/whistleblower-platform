# Testing Guide for Whistleblower Platform

This guide covers all the testing approaches and how to run them for the modern whistleblower platform.

## 🧪 Testing Strategy

Our testing approach includes multiple layers:

1. **Unit Tests** - Testing individual components and functions
2. **Integration Tests** - Testing component interactions
3. **End-to-End Tests** - Testing complete user workflows
4. **Visual Regression Tests** - Ensuring UI consistency
5. **Security Tests** - Validating security features
6. **Performance Tests** - Ensuring optimal performance

## 📋 Test Setup

### Prerequisites

Before running tests, ensure you have:

```bash
# Install Node.js 18+ and npm
node --version  # Should be 18+
npm --version

# Navigate to project directory
cd c:\DM-IRW\whistleblower-modern

# Install dependencies
npm install
```

## 🏃‍♂️ Running Tests

### 1. Unit & Integration Tests (Jest + React Testing Library)

```bash
# Run all unit tests
npm run test

# Run tests in watch mode (for development)
npm run test:watch

# Run tests with coverage report
npm run test:coverage

# Run specific test file
npm test -- homepage.test.tsx

# Run tests matching a pattern
npm test -- --testNamePattern="homepage"
```

**What Unit Tests Cover:**
- Component rendering
- User interactions
- Form validation
- Security features
- Utility functions
- API response handling

### 2. End-to-End Tests (Playwright)

```bash
# First, start the development server
npm run dev

# In another terminal, run E2E tests
npm run test:e2e

# Run E2E tests with UI mode (visual debugging)
npm run test:e2e:ui

# Run specific browser
npx playwright test --project=chromium

# Run specific test file
npx playwright test homepage.spec.ts

# Run tests in headed mode (see browser)
npx playwright test --headed
```

**What E2E Tests Cover:**
- Complete user workflows
- Cross-browser compatibility
- Mobile responsiveness
- Form submissions
- Navigation flows
- Security features

### 3. All Tests

```bash
# Run all test types
npm run test:all
```

## 📊 Test Coverage

### Viewing Coverage Reports

```bash
# Generate and view coverage
npm run test:coverage

# Coverage files are generated in:
# ./coverage/lcov-report/index.html
```

**Coverage Targets:**
- **Lines**: 70%+
- **Functions**: 70%+
- **Branches**: 70%+
- **Statements**: 70%+

## 🔍 Test Categories

### 1. Component Tests

**Homepage Tests (`src/__tests__/page.test.tsx`):**
- ✅ Renders main navigation
- ✅ Displays hero section
- ✅ Shows feature highlights
- ✅ Contains process steps
- ✅ Has proper call-to-action buttons

**Report Form Tests (`src/__tests__/report.test.tsx`):**
- ✅ Renders all form fields
- ✅ Validates required inputs
- ✅ Handles user interactions
- ✅ Shows security messaging
- ✅ File upload functionality

### 2. End-to-End Tests

**Homepage Flow (`tests/e2e/homepage.spec.ts`):**
- ✅ Page loads correctly
- ✅ Navigation works
- ✅ Responsive design
- ✅ All sections visible

**Report Submission (`tests/e2e/report-submission.spec.ts`):**
- ✅ Complete form submission
- ✅ Field validation
- ✅ File upload handling
- ✅ Mobile compatibility
- ✅ Security notices

## 🛡️ Security Testing

### Manual Security Checks

```bash
# Check for common vulnerabilities
npm audit

# Fix automatically fixable issues
npm audit fix

# Check dependencies for known issues
npm ls --depth=0
```

### Security Test Cases

1. **Anonymous Reporting**
   - ✅ No user identification required
   - ✅ IP address not logged
   - ✅ Form data not cached

2. **Data Encryption**
   - ✅ Sensitive data encrypted at rest
   - ✅ HTTPS enforcement
   - ✅ Secure file uploads

3. **Input Validation**
   - ✅ XSS prevention
   - ✅ SQL injection prevention
   - ✅ File type validation

## 📱 Device Testing

### Browser Testing Matrix

| Browser | Desktop | Mobile | Tablet |
|---------|---------|--------|--------|
| Chrome  | ✅      | ✅     | ✅     |
| Firefox | ✅      | ✅     | ✅     |
| Safari  | ✅      | ✅     | ✅     |
| Edge    | ✅      | ✅     | ✅     |

### Responsive Testing

```bash
# Test specific viewport sizes
npx playwright test --project="Mobile Chrome"
npx playwright test --project="Mobile Safari"
```

## 🐛 Debugging Tests

### Unit Test Debugging

```bash
# Debug specific test
npm test -- --detectOpenHandles --forceExit report.test.tsx

# Run test with detailed output
npm test -- --verbose

# Debug with Node.js debugger
node --inspect-brk node_modules/.bin/jest --runInBand
```

### E2E Test Debugging

```bash
# Run with browser visible
npx playwright test --headed

# Debug mode (step through)
npx playwright test --debug

# Generate trace files
npx playwright test --trace on

# View test report
npx playwright show-report
```

## 🔧 Test Configuration

### Jest Configuration (`jest.config.js`)
- Uses Next.js Jest configuration
- JSDOM environment for React components
- Coverage thresholds set to 70%
- Mock setup for Next.js components

### Playwright Configuration (`playwright.config.ts`)
- Multi-browser testing
- Mobile device emulation
- Automatic server startup
- Trace collection on failure

## 📈 Performance Testing

### Lighthouse Testing

```bash
# Install Lighthouse CLI
npm install -g lighthouse

# Run performance audit
lighthouse http://localhost:3000 --output=html --output-path=./lighthouse-report.html

# Run on mobile
lighthouse http://localhost:3000 --preset=mobile
```

### Performance Metrics Targets
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **Total Blocking Time**: < 300ms

## 🚀 Continuous Integration

### GitHub Actions Example

```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm run test:coverage
      - run: npm run test:e2e
```

## 📝 Writing New Tests

### Unit Test Template

```typescript
import { render, screen } from '@testing-library/react'
import '@testing-library/jest-dom'
import MyComponent from '../MyComponent'

describe('MyComponent', () => {
  it('should render correctly', () => {
    render(<MyComponent />)
    expect(screen.getByText('Expected Text')).toBeInTheDocument()
  })
})
```

### E2E Test Template

```typescript
import { test, expect } from '@playwright/test'

test.describe('Feature Name', () => {
  test('should do something', async ({ page }) => {
    await page.goto('/path')
    await expect(page.getByText('Something')).toBeVisible()
  })
})
```

## 🎯 Test Best Practices

1. **Test Names**: Use descriptive names that explain what's being tested
2. **Arrange-Act-Assert**: Structure tests clearly
3. **Mock External Dependencies**: Keep tests isolated
4. **Test User Behavior**: Test what users actually do
5. **Keep Tests Simple**: One assertion per test when possible
6. **Use Page Objects**: For E2E tests, create reusable page objects
7. **Test Edge Cases**: Include error scenarios and boundary conditions

## 🔄 Test Maintenance

### Regular Tasks

1. **Update Test Data**: Keep test data current
2. **Review Coverage**: Ensure new features are tested
3. **Update Dependencies**: Keep testing tools updated
4. **Performance Monitoring**: Regular performance audits
5. **Security Reviews**: Regular security test updates

### When Tests Fail

1. **Check Recent Changes**: What changed since last passing?
2. **Run Locally**: Reproduce the failure locally
3. **Check Logs**: Review test output and error messages
4. **Update Snapshots**: If UI changes are intentional
5. **Fix Root Cause**: Don't just make tests pass

This comprehensive testing approach ensures the whistleblower platform is reliable, secure, and provides a great user experience across all devices and browsers.