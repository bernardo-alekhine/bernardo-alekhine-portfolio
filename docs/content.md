# Adding and Structuring Content

This document explains how to add and organize content within the website. It covers the different content formats, their structures, how they are rendered, and the conventions for adding new content and managing related assets.

## 1. Content Types and Data Structures

The website uses two main content formats: TypeScript data files and MDX documents.

TypeScript files store structured data used to populate specific sections of the website, while MDX documents contain independently rendered project case studies.

### Profile Data

Profile data contains information about certificates, educational background, and professional experience. These entries are stored in TypeScript files under [`src/data/profile`](../src/data/profile/) and rendered on the profile page using their exported data.

#### Certificates

| Property      | Type     | Description                                      |
| ------------- | -------- | ------------------------------------------------ |
| `course`      | `string` | Name of the course.                              |
| `university`  | `string` | Name of the university.                          |
| `period`      | `string` | Year of completion.                              |
| `description` | `string` | Description of the skills covered in the course. |

#### Education

| Property      | Type     | Description                                                                     |
| ------------- | -------- | ------------------------------------------------------------------------------- |
| `course`      | `string` | Name of the course or academic program.                                         |
| `university`  | `string` | Name of the educational institution.                                            |
| `period`      | `string` | Year of enrollment and/or expected year of completion.                          |
| `status`      | `string` | Course status, such as completed or ongoing. Displayed inline after the period. |
| `description` | `string` | Description of the skills covered during the course.                            |

#### Work Experience

| Property     | Type       | Description                                                                        |
| ------------ | ---------- | ---------------------------------------------------------------------------------- |
| `role`       | `string`   | Name of the position or role.                                                      |
| `company`    | `string`   | Name of the company or organization.                                               |
| `period`     | `string`   | Starting and ending period of the experience.                                      |
| `location`   | `string`   | Location associated with the experience.                                           |
| `highlights` | `string[]` | List of highlights describing skills and experience gained or applied in the role. |

#### Skills

| Property     | Type       | Description                                         |
| ------------ | ---------- | --------------------------------------------------- |
| `title`      | `string`   | Title of the skill entry.                           |
| `highlights` | `object[]` | List of highlights associated with the skill entry. |

**`highlights` item properties**

| Property  | Type       | Description                                              |
| --------- | ---------- | -------------------------------------------------------- |
| `label`   | `string`   | Title of the highlight.                                  |
| `content` | `object[]` | Content describing the skills involved in the highlight. |

### Skill Card Content

Contains the textual content displayed in the skill category cards. Each top-level property represents a skill category and acts as its identifier. All categories follow the same internal structure.

#### Skill category properties

| Property      | Type     | Description                                                          |
| ------------- | -------- | -------------------------------------------------------------------- |
| `title`       | `string` | Display title of the skill category.                                 |
| `description` | `string` | Descriptive text displayed in the corresponding skill category card. |

### Project Case Studies

Project case studies are authored as MDX documents and managed through an Astro content collection.

Each document contains frontmatter metadata and an MDX body. The frontmatter provides information used by project cards and project page headings, while the body contains the actual case study content.

#### Project Frontmatter

| Property          | Type                               | Description                                                                              |
| ----------------- | ---------------------------------- | ---------------------------------------------------------------------------------------- |
| `title`           | `string`                           | Display title of the project on its page and card.                                       |
| `tagline`         | `string`                           | Short project description displayed on the card and page.                                |
| `metaDescription` | `string`                           | Description used for the project's search engine metadata.                               |
| `date`            | `Date`                             | Project date, validated using the configured date schema.                                |
| `coverImage`      | `ImageMetadata`                    | Image displayed on the project card.                                                     |
| `coverImageAlt`   | `string`                           | Alternative text describing the cover image.                                             |
| `tags`            | `string[]`                         | Technologies and relevant skills featured in the project.                                |
| `featured`        | `boolean`                          | Determines whether the project appears in the featured projects section on the homepage. |
| `links?`          | `{ label: string; url: string }[]` | Optional list of external links associated with the project.                             |

##### Project tags structure

Project tags should be ordered from broad skill categories to specific technologies and tools. This creates a
consistent hierarchy, progressing from general areas of expertise to the technologies used in each project.

For example:

```markdown
tags: ["Web Development", "UI/UX Design", "Figma", "Astro"]
```

**`links` item properties**

| Property | Type     | Description                  |
| -------- | -------- | ---------------------------- |
| `label`  | `string` | Display text for the link.   |
| `url`    | `string` | URL destination of the link. |

## 2. Content Rendering

The website uses different rendering approaches depending on the content format.

### Rendering TypeScript Data

TypeScript data files are imported directly into the application. Their exported values are accessed through their properties or iterated over to populate corresponding sections and components.

For example, arrays containing certificates or education entries are iterated over to render their respective items.

### Project MDX Documents

Project documents are retrieved through the Astro content collection API.

The project page route uses `getStaticPaths()` to generate a page for each available project in the collection. Frontmatter data is used to populate project cards and page headings.

The MDX body is rendered through the `render()` function, which provides a content component that is included in the project page.

The rendered content is styled through global definitions in [`global.css`](../src/styles/global.css), which apply styles to the content wrapper and its inner HTML elements.

## 3. Adding New Content

### TypeScript Data

For existing content structures, add new entries to their corresponding TypeScript data files, following the established format.

When introducing a new type of data, create the corresponding file under [`src/data`](../src/data/).

### Project Case Study

To add a new project:

1. Create a directory named after the project under [`src/content/projects`](../src/content/projects/).
2. Add the main MDX document, named `index.mdx`.
3. Add the required frontmatter and write the case study content in the document body.
4. Store related images and assets within the project's directory.

For additional content collections, create the corresponding directory under [`src/content`](../src/content/) and configure the collection in the content configuration file.

## Image and Content Conventions

### Image Sources

Use high-resolution source images that can be optimized for rendering on the website.

### Project Images

Project cover images should ideally follow a 16:9 aspect ratio, with a recommended source resolution of 1920 × 1080 pixels.

Keep images and other assets associated with a project within its respective directory.

### Project Tags

There is currently no centralized source of truth for project tags.

Keep tag names consistent across projects, including capitalization. Use initial capitalization where appropriate, while preserving the established casing of technologies and tools.

### Project Descriptions

Project descriptions should provide a concise summary of the project's activities, objectives, or relevant skills demonstrated through its development.

### Project Page Content

Project case studies should explain the problem being addressed, the decisions made during development, the technologies and processes involved, and the resulting implementation.

The content should communicate both the development process and the outcome of the project.
