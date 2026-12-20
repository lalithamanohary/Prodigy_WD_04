# Personal Portfolio Website (Prodigy WD 04)

A static multi-page personal portfolio website built with HTML, CSS, and JavaScript.

## Project Goal
Present a personal profile, services, projects, and contact information in a clean portfolio-style website.

## Key Features
- Multi-page website (`Home`, `About`, `Services`, `Projects`, `Contact`)
- Responsive layout and styled UI components
- Reusable header/navigation across pages
- Static assets organized into `css/`, `js/`, and `images/`

## Tech Stack
- HTML5
- CSS3
- JavaScript (vanilla)
- Static image assets

## Project Structure
```text
Prodigy_WD_04/
├── index.html      # Home page
├── about.html      # About page
├── services.html   # Services page
├── blog.html       # Projects/blog-style page
├── contact.html    # Contact page
├── css/            # Stylesheets
├── js/             # JavaScript files
├── images/         # Images/assets
└── favicon.ico
```

## Setup & Run
This is a static website (no build step required).

1. Clone or download the repository.
2. Open `index.html` in a browser.

Optional local server:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Workflow
```mermaid
flowchart LR
    A[Visitor lands on Home page] --> B[Reads intro/profile]
    B --> C{Navigation choice}
    C --> D[About]
    C --> E[Services]
    C --> F[Projects]
    C --> G[Contact]
    G --> H[User reaches out / hires]
```

## Notes
- Update personal content, links, and contact details in the HTML files before using publicly.
- Some template/demo assets may be unused and can be cleaned up in a future pass.
