# TNK Infranova Website

A static website for TNK Infranova (EPC and infrastructure, India and exports). It is plain HTML and CSS, with no server or database.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `services.html` | Services |
| `about.html` | About Us |
| `contact.html` | Contact |

## Files

- `styles.css`: the shared stylesheet for all pages.
- `images/`: the logo and photos.

| Page | Images used |
|---|---|
| All pages | `logo.png` |
| Home | `home-banner.png`, `home-img1.png`, `home-img2.png`, `home-img3.png` |
| About Us | `about.png` |
| Services | `service-img-1.png`, `service-img-2.png` |

## Run it

Open `index.html` in a browser. An internet connection is needed for Google Fonts and icons.

## Publish it

Upload all the HTML files, `styles.css` and the `images` folder to your web host, keeping the same folder layout.

## Make changes

- **Text and links:** edit the HTML file for that page. The header and footer are repeated in every page, so change all four.
- **Images:** replace the file in `images/`, keeping the same name.
- **Styles:** `styles.css` was built with Tailwind CSS 3.4.17 (with the forms and container-queries plugins) and contains only the classes in use. A new Tailwind class needs the stylesheet rebuilt. The build configuration is not included in this package.

## Contact details shown on the site

- Phone: +91 98850 41151
- Email: info@tnkinfranova.com
- Address: 3-68-B, 3rd Ward, Nagayalanka (P.O) & (M.D), Krishna (D.T), Andhra Pradesh - 521120

## Contact form

The form emails inquiries to info@tnkinfranova.com through FormSubmit (formsubmit.co). The first submission from the live site triggers an activation email to that address; click the link in it once, then submit again to test.
