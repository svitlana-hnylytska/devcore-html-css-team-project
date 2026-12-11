# Organic Shop | Online Store Landing Page

A responsive single-page website for Organic Shop, a store of organic products. The page presents the brand, its mission and product assortment, and lets visitors get in touch with the shop.

Built cooperatively by a 9-developer team as an educational project, where each teammate was responsible for one section of the page.

The website helps:

- learn about the shop and its mission;
- discover the benefits of choosing organic products;
- explore the product assortment;
- read customer reviews;
- find answers to frequently asked questions;
- contact the shop.
  
## About project

Responsive landing page for Organic Shop, a team project built with HTML, CSS and JavaScript.

🔗 Live demo: https://belinskiy-and.github.io/devcore-html-css-team-project/
### Design and layout

**Figma:**
  [View design](https://www.figma.com/design/4xhaCU0CwIT5Q6M1bX038Q/Organic-store?node-id=5999-10563&t=paZuSTq47zFW1sC0-1)
### Features

- Responsive layout for mobile, tablet and desktop
- Modular HTML structure: each section is a separate partial
- Mobile burger menu
- Smooth navigation between sections via anchor links
- SVG sprite for icons and logo

### Project structure
```
devcore-html-css-team-project/
├── .github/            # GitHub configuration
├── src/                # Application source code
│   ├── css/            # Stylesheets (base, components, layout)
│   ├── img/            # Images and SVG assets (logo, sprite.svg with icons)
│   ├── js/             # Component scripts (FAQ accordion, mobile menu)
│   ├── partials/       # HTML partials, one per page section
|   ├── public/         # Static files (favicon)
│   ├── index.html      # Main HTML file, sections are imported via <load src=«» />
│   └── main.js         # Main JavaScript entry module
├── .editorconfig       # Editor settings
├── .gitignore
├── .prettierrc.json    # Code formatting configuration for Prettier
├── package-lock.json
├── package.json        # Dependencies and npm scripts
├── README.md
└── vite.config.js      # Vite configuration
```

### Tech stack

- HTML5 (partials included via `<load src=«...»>`)
- CSS3 (Flexbox, CSS variables, media queries)
- JavaScript (ES modules)
- Vite as the dev server and bundler
- modern-normalize for the CSS reset
- Google Fonts: Public Sans, Chivo

### Breakpoints

The project is built mobile-first:

| Device      | Width       |
| ----------- | ----------- |
| **Mobile**  | up to 767px |
| **Tablet**  | from 768px  |
| **Desktop** | from 1440px |

### Project run
clone the repository
```
git clone https://github.com/belinskiy-and/devcore-html-css-team-project.git
cd devcore-html-css-team-project
```
install dependencies
```
npm install
```
start the dev server
```
npm run dev
```
The dev server runs at http://localhost:5173.

### Team workflow

- main is the stable branch, no direct commits to it
- Each task is done in a separate branch created from main
- Changes go to main through a Pull Request with a code review

### Team

| Section         | Developer                                                   |
| --------------- | ----------------------------------------------------------- |
| **Header**      | [Andrii Belinskiy](https://github.com/belinskiy-and)        |
| **Hero**        | Dmytro Narovskyi                                            |
| **Mission**     | [Tetiana Tulska](https://github.com/ttulska-debug)          |
| **Benefits**    | [Taisiia Vanina](https://github.com/tayavanina)             |
| **Assortment**  | Artem Siromakha                                             |
| **Feedbacks**   | [Kateryna Lieunova](https://github.com/leunovakate)         |
| **FAQ**         | [Ostap Komar](https://github.com/komar1811)                 |
| **Contacts**    | Inna Ukhal                                                  |
| **Footer**      | [Svitlana Hnylytska](https://github.com/svitlana-hnylytska) |
| **Mobile menu** | [Andrii Belinskiy](https://github.com/belinskiy-and)        |
