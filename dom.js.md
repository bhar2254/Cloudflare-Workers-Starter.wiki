
`dom.js` is a JavaScript module designed for creating user interfaces with Bootstrap 5, specifically for Cloudflare Workers. The module provides a set of classes and methods to generate HTML elements, forms, and entire web pages programmatically.

<!--more-->

## Table of Contents

- [Installation](#installation)
- [String Prototype Extension](#string-prototype-extension)
- [Classes](#classes)
  - [HtmlElement](#htmlelement)
  - [FormInput](#forminput)
  - [Form](#form)
  - [Page](#page)
- [Usage Examples](#usage-examples)

# `dom.js` Module Documentation

## Installation

To use the `dom.js` module, simply include it in your project by importing the necessary classes:

```javascript
import { HtmlElement, FormInput, Form, Page } from './dom.js';
```

## String Prototype Extension

The module extends the `String` prototype with a method to capitalize the first character of a string:

```javascript
String.prototype.capitalizeFirstChar = function () {
    return this.charAt(0).toUpperCase() + this.slice(1);
};
```

## Classes

### HtmlElement

The `HtmlElement` class is used to create and manage HTML elements.

#### Constructor

```javascript
constructor(args)
```

- `args`: An object containing properties to initialize the HTML element.

#### Properties

- `tag`: The HTML tag of the element (default is `'div'` if the tag is not valid).
- `attributes`: An object containing key-value pairs of attributes.
- `content`: The inner content of the element.
- `parent`: The parent element.
- `children`: An array of child elements.

#### Methods

- `addChild(child)`: Adds a child element.
- `render()`: Renders the HTML element as a string.
- `renderChildren()`: Renders all child elements as a string.

#### Example

```javascript
const element = new HtmlElement({
    tag: 'div',
    attributes: { class: 'container' },
    content: 'Hello, world!'
});
console.log(element.render());
```

### FormInput

The `FormInput` class is used to create form input elements.

#### Constructor

```javascript
constructor(args)
```

- `args`: An object containing properties to initialize the form input element.

#### Properties

- `key`: The key or name attribute of the input.
- `type`: The type of the input (e.g., `'input'`, `'select'`, `'textarea'`).
- `label`: The label of the input.
- `options`: An array of options for select inputs.
- `value`: The value of the input.
- `placeholder`: The placeholder text for the input.

#### Methods

- `render()`: Renders the form input element as a string.

#### Example

```javascript
const input = new FormInput({
    key: 'username',
    type: 'input',
    label: 'Username',
    placeholder: 'Enter your username'
});
console.log(input.render());
```

### Form

The `Form` class is used to create forms.

#### Constructor

```javascript
constructor(args)
```

- `args`: An object containing properties to initialize the form.

#### Properties

- `method`: The form submission method (e.g., `'GET'`, `'POST'`).
- `action`: The form action URL.
- `fields`: An array of form input elements.

#### Methods

- `addField(field)`: Adds a form input field.
- `render()`: Renders the form as a string.

#### Example

```javascript
const form = new Form({
    method: 'POST',
    action: '/submit',
    fields: [
        { key: 'username', type: 'input', label: 'Username' },
        { key: 'password', type: 'input', label: 'Password', placeholder: 'Enter your password' }
    ]
});
console.log(form.render());
```

### Page

The `Page` class is used to create entire web pages.

#### Constructor

```javascript
constructor(args)
```

- `args`: An object containing properties to initialize the page.

#### Properties

- `header`: The header HTML content.
- `brand`: The brand name or logo.
- `navbar`: An array of navigation bar items.
- `body`: The body content of the page.
- `footer`: The footer HTML content.

#### Methods

- `render()`: Renders the entire page as a string.

#### Example

```javascript
const page = new Page({
    title: 'My Page',
    brand: 'My Brand',
    navbar: [{ text: 'Home', link: '/' }, { text: 'About', link: '/about' }],
    body: '<p>Welcome to my page!</p>',
    footer: '<p>&copy; 2024 My Brand</p>'
});
console.log(page.render());
```

## Usage Examples

### Creating a Simple HTML Element

```javascript
const element = new HtmlElement({
    tag: 'p',
    content: 'This is a paragraph.'
});
console.log(element.render());
```

### Creating a Form Input

```javascript
const input = new FormInput({
    key: 'email',
    type: 'input',
    label: 'Email',
    placeholder: 'Enter your email'
});
console.log(input.render());
```

### Creating a Form

```javascript
const form = new Form({
    method: 'POST',
    action: '/login',
    fields: [
        { key: 'email', type: 'input', label: 'Email' },
        { key: 'password', type: 'input', label: 'Password', placeholder: 'Enter your password' }
    ]
});
console.log(form.render());
```

### Creating a Web Page

```javascript
const page = new Page({
    title: 'Example Page',
    brand: 'Example Brand',
    navbar: [{ text: 'Home', link: '/' }, { text: 'Contact', link: '/contact' }],
    body: '<h1>Welcome to the Example Page</h1>',
    footer: '<p>&copy; 2024 Example Brand</p>'
});
console.log(page.render());
```

This documentation provides an overview of the `dom.js` module, its classes, and usage examples. For more detailed information and advanced usage, refer to the module's source code.