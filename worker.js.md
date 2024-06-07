`worker.js` is a Cloudflare Worker script designed for Bootstrap UI development. This script utilizes Cloudflare's edge computing capabilities to serve dynamic HTML content for a website. The module incorporates Bootstrap for styling and Chart.js for data visualization.

## Table of Contents

- [Site Metadata](#site-metadata)
- [Imported Modules](#imported-modules)
- [HTML Header and Footer](#html-header-and-footer)
- [Main Function](#main-function)
- [Usage Examples](#usage-examples)

## Site Metadata

The `site_meta` object contains metadata and navigation information for the site:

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

### Properties

- `title`: The title of the site.
- `url`: The URL of the site.
- `copyright`: The copyright holder.
- `navbar`: An array of navigation items.

## Imported Modules

The script imports necessary functions and classes from other modules:

```javascript
import { getParameterByName, rawHtmlResponse } from './std';
import { Form, Page } from './dom';
```

- `getParameterByName`: A function to get query parameters by name.
- `rawHtmlResponse`: A function to return raw HTML responses.
- `Form`: A class for creating forms.
- `Page`: A class for creating web pages.

## HTML Header and Footer

The `_headerDef` and `_footerDef` constants define the HTML header and footer content, including links to stylesheets and scripts:

### Header

```javascript
const _headerDef = `<meta name="viewport" content="width=device-width,initial-scale=1"/>
    <link rel="icon" type="image/x-icon" href="https://blaineharper.com/assets/favicon.ico">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="https://parking.indianhills.edu/stylesheets/ihcc.css">
    <link rel="stylesheet" href="https://parking.indianhills.edu/stylesheets/bs.add.css">
    <link rel="stylesheet" href="https://parking.indianhills.edu/stylesheets/bs.add.dev.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/2.9.4/Chart.js"><\/script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.1/jquery.min.js"><\/script>
    <script src="/js/jQuery.dirty.js"><\/script>
    <script src="https://cdn.datatables.net/v/dt/jszip-2.5.0/dt-1.13.4/b-2.3.6/b-html5-2.3.6/b-print-2.3.6/datatables.min.js"><\/script>
    <script src="https://kit.fontawesome.com/5496aaa581.js" crossorigin="anonymous"><\/script>`;
```

### Footer

```javascript
const copyright = `<span id="footerText">${new Date().getFullYear()} © ${site_meta.copyright}</span>`;
const _footerDef = `<div class="mx-auto">
        <div id="footer_motto" class="mx-auto ihcc-left-bar p-3 shadow-lg ihcc-sand bg-gradient text-center panel rounded-0" style="width:15%; min-width:10rem; margin-bottom:7.5rem;">
            <i>Start your own Cloudflare Worker project <a href="https://github.com/bhar2254/cloudflare-workers-starter">here!</a></i>
        </div>
    </div>
    <footer id="mainFooter" class="mx-auto shadow-lg p-2 text-center ihcc-light-grey bg-gradient sticky-footer">
        ${copyright}
    </footer>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-C6RzsynM9kWDrMNeT87bh95OGNyZPhcTNXj1NW7RuBCsyN/o0jlpcV8Qyq46cDfL" crossorigin="anonymous"><\/script>`;
```

### Setting Header and Footer Definitions

```javascript
Page.setDefs({ header: _headerDef, footer: _footerDef });
```

## Main Function

The `fetch` function is the main entry point for the Cloudflare Worker. It handles incoming requests and generates appropriate HTML responses based on the request URL:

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

### Example Usage

To use the `worker.js` script, deploy it as a Cloudflare Worker:

1. **Create a new Worker**:
   - Log in to your Cloudflare account.
   - Go to the "Workers" section.
   - Create a new Worker and copy the contents of `worker.js` into the editor.

2. **Deploy the Worker**:
   - Save and deploy the Worker.
   - Access the Worker via its assigned URL to see the dynamic HTML pages.

### Accessing Different Pages

- **Home Page**: Navigate to the root URL `/` to see the home page with a "Hello World!" message.
- **Developer Page**: Navigate to `/developer` to see information about the developer.
- **Projects Page**: Navigate to `/projects` to see links to other projects.
- **404 Page**: Any other URL will display a 404 error page with a custom message.

This documentation provides an overview of the `worker.js` module, its main components, and usage examples. For more detailed information and advanced usage, refer to the module's source code.