# Guide for Using IDs and Classes in HTML

## Naming Convention for Classes and IDs

[BEM (Block Element Modifier)](https://en.bem.info/methodology/) is a methodology for organizing HTML and CSS in a clear and maintainable way. Here’s the naming convention to follow:

## 1. BEM Structure
- Block: A component or section. Example: `navbar`, `button`, `card`.
- Element: A part of a block. Example: `navbar__item`, `card__header`.
- Modifier: A variation of a block or element. Example: `button--primary`, `navbar__item--active`.

![Block and elements](https://en.bem.info/cPrdQL4EZZdhPIrcYOayygPBSm4.png)

Here is an exemple if using BEM and tailwind.
```html 
<nav class="navbar bg-white border-gray-200 px-4 py-2.5 dark:bg-gray-800 shadow-md">
  <div class="navbar__container container flex flex-wrap justify-between items-center mx-auto">
    <a href="/" class="navbar__brand flex items-center">
      <span class="navbar__title self-center text-xl font-semibold whitespace-nowrap dark:text-white">{{ title }}</span>
    </a>

    <div class="navbar__auth flex items-center md:order-2">
      <!-- Login Button -->
      @if (!isLoggedIn) {
        <button
          id="login-button"
          (click)="login()"
          class="navbar__auth-button text-white bg-blue-600 hover:bg-blue-700 focus:ring-4 focus:outline-none focus:ring-blue-300 font-medium rounded-lg text-sm px-5 py-2.5 text-center mr-3 md:mr-0 dark:bg-blue-500 dark:hover:bg-blue-600 dark:focus:ring-blue-700"
        >
          Login
        </button>
      } @else {
        <!-- User Info and Logout Button -->
        <div class="navbar__user flex items-center gap-4">
          <span id="welcome-user" class="navbar__user-message text-gray-800 dark:text-white hidden md:block">Welcome, {{ user?.username }}</span>
          <button
            id="logout-button"
            (click)="logout()"
            class="navbar__auth-button text-white bg-red-600 hover:bg-red-700 focus:ring-4 focus:outline-none focus:ring-red-300 font-medium rounded-lg text-sm px-5 py-2.5 text-center dark:bg-red-500 dark:hover:bg-red-600 dark:focus:ring-red-700"
          >
            Logout
          </button>
        </div>
      }
    </div>
  </div>
</nav>
```

**This only applies to personalised and necessary elements for exemple we are using tailwind so if elements already exist we dont need to follow theses.**

## 2. Naming Rules
- Classes:
  - Block: `block-name`
  - Element: `block-name__element-name`
  - Modifier: `block-name--modifier-name`

- ID: 
    - IDs are used to target specific elements for interaction.
  - Used for unique references: `#navbar`, `#button-submit`.

## 3. HTML and CSS Examples
```html
<!-- button.component.html -->
<button class="button button--primary">
  <span class="button__icon">Icon</span>
  Submit
</button>
```

```scss
/* button.component.scss */
.button {
  padding: 10px 20px;
  background-color: #3498db;
}

.button--primary {
  background-color: #1abc9c;
}

.button__icon {
  margin-right: 10px;
}
```

## 4. Best Practices
- Use reusable classes.
- Avoid styling with IDs in CSS.
- Prefer classes over IDs for reusability.