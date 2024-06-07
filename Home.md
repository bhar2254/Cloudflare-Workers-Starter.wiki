Welcome to the documentation wiki for `worker.js` and `dom.js`. This page serves as the central hub for all information related to these modules, which are designed to facilitate UI development on Cloudflare Workers using Bootstrap.

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Modules](#modules)
    - [dom.js](#domjs)
        - [HtmlElement](#htmlelement)
        - [FormInput](#forminput)
        - [Form](#form)
        - [Page](#page)
    - [worker.js](#workerjs)
        - [Site Metadata](#site-metadata)
        - [Imported Modules](#imported-modules)
        - [HTML Header and Footer](#html-header-and-footer)
        - [Main Function](#main-function)
4. [Usage Examples](#usage-examples)
    - [Creating HTML Elements](#creating-html-elements)
    - [Creating Forms](#creating-forms)
    - [Creating Web Pages](#creating-web-pages)
    - [Deploying Cloudflare Worker](#deploying-cloudflare-worker)
5. [External Resources](#external-resources)

## Overview

This documentation covers two main modules:
- **`dom.js`**: A module for creating HTML elements, forms, and web pages programmatically.
- **`worker.js`**: A Cloudflare Worker script for serving dynamic HTML content using the components created with `dom.js`.

## Installation

To use these modules, include them in your JavaScript project. Here’s how you can import the necessary classes:

### `dom.js`

```javascript
import { HtmlElement, FormInput, Form, Page } from './dom.js';
```

### `worker.js`

```javascript
import src_default from './worker.js';
```

## Modules

### dom.js

The `dom.js` module provides classes to create HTML elements, forms, and pages.

#### HtmlElement

- **Constructor**: `HtmlElement(args)`
- **Methods**: `addChild(child)`, `render()`, `renderChildren()`

#### FormInput

- **Constructor**: `FormInput(args)`
- **Methods**: `render()`

#### Form

- **Constructor**: `Form(args)`
- **Methods**: `addField(field)`, `render()`

#### Page

- **Constructor**: `Page(args)`
- **Methods**: `render()`

### worker.js

The `worker.js` script handles requests and serves dynamic HTML pages.

#### Site Metadata

```javascript
const site_meta = {
    title: 'Cloudflare Starter Worker',
    url: 'https://cloudflare-starter-worker.blaineharper.com',
    copyright: 'Blaine Harper',
    navbar: [{
        text: 'About',
        links: [{
            text: 'The Developer',
            link: '/developer'
        },{
            text: 'Other Projects',
            link: '/projects'
        }],
    }]
}
```

#### Imported Modules

```javascript
import { getParameterByName, rawHtmlResponse } from './std';
import { Form, Page } from './dom';
```

#### Main Function

```javascript
var src_default = {
    async fetch(request, env, ctx) {
        const url = request.url;
        const { host, protocol, pathname } = new URL(request.url);
        switch (pathname) {
            case "/": {
                const page_title = 'Home';
                const page = new Page({
                    brand: site_meta.title,
                    navbar: site_meta.navbar,
                    title: `${site_meta.title} | ${page_title}`,
                    body: `Hello World!`
                });
                return rawHtmlResponse(page.render());
            }
            case "/developer": {
                const page_title = 'Developer';
                const page = new Page({
                    brand: site_meta.title,
                    navbar: site_meta.navbar,
                    title: `${site_meta.title} | ${page_title}`,
                    body: `Hi! My name's Blaine. I make websites and other JavaScript applications. If you're interested in creating your own JavaScript projects like this one, check out my <a href="https://github.com/bhar2254">GitHub</a> or check out my site <a href="https://blaineharper.com">BlaineHarper.com</a> for (possibly?) up to date details`
                });
                return rawHtmlResponse(page.render());
            }
            case "/projects": {
                const page_title = 'Projects';
                const page = new Page({
                    brand: site_meta.title,
                    navbar: site_meta.navbar,
                    title: `${site_meta.title} | ${page_title}`,
                    body: `If you'd like to view my other projects, check out my <a href="https://github.com/bhar2254">GitHub</a>!`
                });
                return rawHtmlResponse(page.render());
            }
            default: {
                const page_title = '404';
                const page = new Page({
                    ...site_meta,
                    title: `${site_meta.title} | ${page_title}`,
                    body: `<span class="fs-3">${page_title}</span> <hr> PAGE NOT FOUND! Head <a href="/">home</a> to try and find what you're looking for.<br><br>If you believe this is in error, contact the IT Helpdesk at helpdesk@indianhills.edu.`
                });
                return rawHtmlResponse(page.render());
            }
        }
    }
}
```

## Usage Examples

### Creating HTML Elements

```javascript
const element = new HtmlElement({
    tag: 'p',
    content: 'This is a paragraph.'
});
console.log(element.render());
```

### Creating Forms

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

### Creating Web Pages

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

### Deploying Cloudflare Worker

1. **Create a new Worker**:
   - Log in to your Cloudflare account.
   - Go to the "Workers" section.
   - Create a new Worker and copy the contents of `worker.js` into the editor.

2. **Deploy the Worker**:
   - Save and deploy the Worker.
   - Access the Worker via its assigned URL to see the dynamic HTML pages.

## External Resources

- [Bootstrap Documentation](https://getbootstrap.com/docs/)
- [Chart.js Documentation](https://www.chartjs.org/docs/)
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)

For more detailed information and advanced usage, refer to the module's source code and external documentation resources.