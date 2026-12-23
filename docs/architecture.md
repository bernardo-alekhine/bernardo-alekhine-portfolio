# Project Architecture

This document describes the project's architecture, covering its structure, organization, and interactions between
components, pages, and layouts. It also outlines the application's operational flow and relevant architectural
decisions.

## 1. Application Structure

The project follows a component-based structure, with files organized according to their responsibilities.

The application source code is contained in [`src/`](../src/), which includes the following directories:

- **components:** Reusable interface elements, including icons, fields, containers, cards, and page sections.
- **content:** Content used to generate project case-study pages, primarily through MDX files and their associated assets.
- **data:** TypeScript files containing structured information used throughout the website, such as certificates,
  education, and professional experience.
- **layouts:** Defines the overall HTML structure shared by pages. Currently, the project uses one main layout.
- **pages:** Contains the website's pages and route definitions. Pages compose layouts and components, while dynamic
  routes are used to generate individual project pages.
- **styles:** Contains global typography, color variables, and other styles, including scoped styles, special classes,
  and overrides.

Pages act as the main composition layer: they combine the appropriate components and sections and render them within
the shared layout. Astro handles route generation based on the project's page structure.

Components primarily use reusable Tailwind CSS utility classes, with custom styles and overrides where necessary.
The project also defines shared styling resources, such as the color variables in
[`src/styles/token-colors.css`](../src/styles/token-colors.css), which provide matching values for light and dark
themes, and responsive typography styles.

Some components and pages also use JavaScript where interaction or client-side behavior is required.

## 2. Routing and Page Organization

The website uses Astro's file-based routing system. Its pages are organized around the following routes:

- **Home (`/`):** The landing page, featuring an overview of the portfolio, my skills, technologies, and contact
  information.
- **Projects (`/projects`):** Displays the project gallery and acts as the parent route for individual project case
  studies.
- **Project pages (`/projects/[slug]`):** Dynamically generated pages containing the detailed content of individual
  projects.
- **Profile (`/profile`):** Presents academic and professional background, including education, experience, and
  certificates.
- **404:** Handles requests for routes that do not exist.

The project also loads Astro's `ClientRouter` through the main layout to handle navigation between pages without
requiring a full page reload.

## 3. Component and Layout Relationships

The main layout provides the shared structure used by the website's pages. Individual pages then compose their content
using components and sections according to their purpose.

Components are organized using a hybrid approach:

- **Type-based organization:** Reusable components are grouped according to their technical role or functionality,
  such as cards, buttons, and icons.
- **Feature-based organization:** Components and sections associated with specific website features are grouped
  accordingly, such as profile content and navigation.

This allows common interface elements to be reused while keeping feature-specific content organized around its purpose.

Pages are responsible for assembling these elements and supplying the necessary content. Components receive data
through their properties where applicable, allowing the same component structure to render different content.

## 4. Content Collections and Data Flow

The project uses two approaches to supply dynamic content: direct TypeScript imports and Astro content collections.

### Direct TypeScript imports

Structured information that is primarily text-oriented and specific to a particular page is maintained in TypeScript
files.

Examples include certificates, academic background, and professional experience. These files are imported by the
relevant Astro page or component, iterated over, and passed to reusable components through their properties.

This approach keeps relatively lightweight and page-specific information simple to maintain without requiring a content
collection for every type of data.

### Astro content collections

Project case studies use Astro content collections to organize and generate individual project pages.

The collection uses MDX files located in [`src/content/projects/`](../src/content/projects/), allowing each project to
contain structured frontmatter, written content, and associated images or other assets.

The dynamic project route, defined in [`src/pages/projects/[slug].astro`](../src/pages/projects/[slug].astro), uses
this collection to render the corresponding case-study page based on its slug.

This approach is more suitable for project content because each entry contains a larger amount of structured
information and needs to generate its own page.

The project collection is retrieved inside the `getStaticPaths()` function exported by the dynamic project route.
Astro uses this function to determine which project routes should be generated during the build. Each collection entry
provides the corresponding slug and is passed to the page through its properties, allowing the dynamic route to render
the appropriate project content.

## 5. Relevant Architectural Decisions

### Component and style organization

The project favors individual applications of Tailwind CSS utility classes for component-specific styling instead of
centralizing every style in a large collection of generic classes.

This keeps styles close to the elements they affect and avoids creating overly broad abstractions for components with
different visual requirements.

Reusable wrapper components are used where they meaningfully reduce duplication, such as for certificate and experience
item structures on the profile page.

The component directory is organized primarily by component type, while page sections are organized around their
respective features. This hybrid approach balances reuse with feature-specific organization.

### Theme and typography

The website uses CSS variables to define its main color values, with corresponding values for light and dark themes.
Theme changes are handled by switching the relevant theme attributes, allowing the same components to adapt without
requiring separate stylesheets.

The typography styles use CSS `clamp()` functions to provide responsive font sizing across different viewport
dimensions. This offers more fluid scaling than relying exclusively on fixed font sizes or predefined breakpoints.

### SVG components and visual elements

Technology logos, custom icons, and other visual elements are implemented as individual Astro components containing
their SVG markup.

Tailwind utility classes such as `w-full` and `h-full` allow these elements to adapt to the dimensions of their parent
containers, which are responsible for constraining their displayed size.

### Frontend-oriented architecture

The project was designed as a frontend-focused, content-driven website. Its functionality does not require a dedicated
backend or complex server-side data operations.

This keeps the overall architecture relatively simple and prioritizes the website's content, presentation, and
deployment.

## 6. Hosting and Deployment

The website is hosted on Vercel and uses Astro's build process to generate the application for deployment.

The deployment is integrated with GitHub and Vercel, which automatically trigger the build and deployment process when
changes are merged into the `main` branch. Vercel performs the necessary build checks before publishing the updated
website to production.

## 7. User Interface and Navigation

### Interface organization

The website was designed to provide a clean and focused presentation of the portfolio, prioritizing its essential
content and functionality.

The interface is responsive and adapts to different device sizes. Lighthouse audits are used to identify and address
relevant accessibility and performance issues.

Projects are presented through cards that link to their respective case-study pages. The landing page also features
cards representing technologies and skills, using text, SVGs, or custom visual elements where appropriate.

The contact section is integrated into the landing page rather than being placed on a separate page, keeping the
information accessible without introducing an additional route for a relatively small amount of content.

The projects page provides a gallery containing all projects, including any that are not featured on the landing page.

### Responsive navigation

The navigation adapts to the available screen size.

On mobile devices, the website uses two navigation bars:

- The top navigation contains the logo, which links to the homepage, and the theme toggle.
- The bottom navigation provides the main route navigation.

This arrangement keeps the primary navigation within easy reach and avoids relying on a dropdown menu for the main
navigation.

On larger screens, the bottom navigation is hidden and the main navigation is moved to the top navigation bar,
alongside the logo and theme toggle.

### Theme preference

The website provides light and dark themes through a theme toggle. It does not currently include a dedicated settings
system for saving a custom theme preference.

The website uses the user's system theme preference as the default whenever a new session begins. If the user manually
changes the theme, their selection is maintained for the remainder of the current browser session. This approach avoids
implementing a persistent custom theme preference while keeping the interface adaptable to user preferences.
