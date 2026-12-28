# Dominion Medical Website

A static, multi-page website for a medical practice called Dominion. It is built with HTML, CSS and Bootstrap on top of a W3Layouts starter template.

## Pages

| Page | Contents |
| --- | --- |
| `index.html` | Home page with a hero section, overview of health care services and a certificates and standards section |
| `about.html` | About the company, private care services and the doctors |
| `services.html` | List of services and a free medical checkup call to action |
| `contact.html` | Contact details and a "Drop Us a Message" form |

## Tech stack

- HTML5 and CSS (`assets/css/style-starter.css`)
- Bootstrap and jQuery 3.3.1
- Owl Carousel for sliders
- Font Awesome icons

## Project structure

```
index.html
about.html
services.html
contact.html
assets/
  css/     Stylesheet
  js/      Bootstrap, jQuery, Owl Carousel
  fonts/   Font Awesome
```

## Getting started

No build step is needed. Open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

The contact form posts to the template provider's form handler (`sendmail.w3layouts.com`); replace the form `action` with your own handler before using it for real messages.

## Credits

The layout is based on a W3Layouts starter template. See `starter-license-W3Layouts.txt` for its usage terms.
