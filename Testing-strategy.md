# Testing Strategy

We follow Behavior-Driven Development (BDD) as our default testing approach. This means that we test behaviors rather than individual pieces of code. If a unit test does not follow BDD principles, it must be justified.

Additionally, we use assertions in the setup phase of our tests to ensure that failures occur early and for the correct reasons, rather than due to unrelated issues.

## Unit Testing in Angular

In Angular, the convention is to create a unit test for each component. These are stored in `*.component.spec.ts` files.

Our unit tests use the [Jasmine](https://jasmine.github.io/) framework to describe and implement test cases. Tests are executed using [Karma](https://karma-runner.github.io/), which acts as a test runner, automatically building and running the tests in watch mode when executing `ng test`.  

Unit tests are the recommended method for testing Angular components, as they allow us to maximize test coverage while keeping the tests fast, reliable, and independent of external systems.

## Behavior-Driven Development (BDD) in Unit Testing

Although we use unit tests, we apply BDD principles to structure our tests around expected behaviors rather than individual functions or methods.

### BDD
Instead of testing isolated methods, we test how a component behaves in different scenarios. This ensures that:
- The entire flow of a feature is tested cohesively.  
- The tests validate user interactions and expected outcomes rather than implementation details.  
- We can focus on how the component reacts to different inputs, events, and errors.

### Example: BDD in Unit Tests
Let's say we have a `LoginComponent` that interacts with an `AuthService`. Instead of testing individual methods (`login()`, `logout()`, etc.), we test the behavior of the component as a whole.  

#### Test case: Display an error message when login fails

  ```ts
it('should show an error message when login fails', async () => {
  // Given: The AuthService rejects the login request
  mockAuthService.login.and.rejectWith(new Error('Invalid credentials'));

  // When: The user tries to log in
  await component.login();
  fixture.detectChanges();

  // Then: The error message should be displayed
  const errorElement = fixture.debugElement.query(By.css('#error'));
  expect(errorElement).toBeTruthy();
  expect(errorElement.nativeElement.textContent).toContain('Invalid credentials');
});
```

This test does not check the implementation details of `AuthService.login()`. Instead, it verifies that the component reacts correctly to a login failure by displaying an error message.

## Changes from the Initial Testing Strategy

### Original Plan
Our initial strategy also followed BDD, but we initially intended to use an end-to-end (E2E) testing framework, specifically [Playwright](https://playwright.dev/).  

We aimed to use Playwright to:
- Perform high-level integration tests by simulating real user interactions.  
- Ensure that multiple components and services work correctly together.
- Detect issues in the entire application flow, rather than just individual components.

## Challenges with Playwright

  ### 1. Difficulty Mocking Angular Services
One of the biggest challenges we faced was mocking dependency injection for services used inside specific components.

  In Angular, services are injected using:
  ```ts
private readonly authService = inject(AuthService);
```
This means that Playwright cannot simply override the service as we would in a unit test. Instead, we needed to inject a mock service at the browser level, which Playwright executes in the page context.

### 2. Attempted Mocking Approach in Playwright
We tried injecting a mock service using Playwright’s `page.evaluate()` function:

  ```ts
test.beforeEach(async ({ page }) => {
  // Default mock auth service (following createMockAuthService pattern)
  await page.evaluate(() => {
    window.mockAuthService = {
      isAuthenticated: async () => false,
      getUser: async () => null,
      login: async () => {},
      logout: async () => {}
    };

    // Mock inject function to return our mock service
    const originalInject = window.inject;
    window.inject = (token: any) => {
      if (token.name === 'AuthService') {
        return window.mockAuthService;
      }
      return originalInject ? originalInject(token) : null;
    };
  });

  await page.goto('/', { waitUntil: 'networkidle' });
});
```
### 3. The Problem: `window.inject` Does Not Exist in Angular
When running the test, we encountered an error:

```
Error: page.evaluate: window.ng is undefined
```
The issue was that Angular’s injection system (`inject()`) does not exist on the `window` object in the browser.

Unlike frameworks like React, where dependency injection is manual, Angular uses its own built-in Dependency Injection (DI) system, which Playwright cannot override directly in the browser context.

_This problem explain why unit tests were implemented after the Layout was created._

## Final Decision & Solution
Since mocking services inside Playwright was not feasible, we decided to abandon E2E testing with Playwright and instead focus entirely on unit testing using Angular’s built-in tools (`Jasmine` and `Karma`).

By doing this, we ensure that:
- All business logic is thoroughly tested with unit tests.  
- Mocking is handled natively by Angular’s testing utilities.  
- Test execution remains fast and reliable, without dependencies on an external E2E framework.

### Alternative E2E Testing Options
If we need E2E tests in the future, we could consider:
- Using Cypress, which has better support for Angular.
- Writing API integration tests to validate the backend without UI complexity.

## Conclusion
Our testing strategy is now fully focused on unit tests, applying BDD principles to verify component behaviors rather than isolated methods. Although Playwright could have provided higher-level integration tests, the difficulties with mocking services in Angular made it impractical.

By leveraging unit tests with Jasmine and Karma, we maintain high test coverage, stability, and efficient debugging while ensuring that our components behave as expected in various scenarios.

If you whant to check the full code here is the correspondent [commit](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-FRONT-END/commit/53929e84c95f281f49c4e46ea17e0820b6618aba).
