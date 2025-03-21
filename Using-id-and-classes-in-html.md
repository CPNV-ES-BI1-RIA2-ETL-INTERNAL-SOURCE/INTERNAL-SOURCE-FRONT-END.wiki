# Guide for Using IDs and Classes in HTML

## Naming Convention for Classes and IDs

[BEM (Block Element Modifier)](https://en.bem.info/methodology/) is a methodology for organizing HTML and CSS in a clear and maintainable way. Here’s the naming convention to follow:

## 1. BEM Structure
- Block: A component or section. Example: `navbar`, `button`, `card`.
- Element: A part of a block. Example: `navbar__item`, `card__header`.
- Modifier: A variation of a block or element. Example: `button--primary`, `navbar__item--active`.

![Block and elements](https://en.bem.info/cPrdQL4EZZdhPIrcYOayygPBSm4.png)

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