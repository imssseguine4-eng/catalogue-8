# The Catalogue Savvy Blog

This repository contains the static HTML and CSS files for "The Catalogue Savvy," an inspirational companion blog for the main `cataloguethisweek.com` website. The site is designed to motivate and empower readers to see saving money as a positive tool for achieving their life goals, built entirely without JavaScript.

## Project Overview

The blog's purpose is to shift the perspective on grocery savings from a chore to an empowering act. It features motivational stories that illustrate how strategic shopping can lead to achieving dreams, improving well-being, and strengthening family bonds. It supports the main `cataloguethisweek.com` platform by providing uplifting content that drives traffic from users seeking not just deals, but also inspiration.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** French (Canada)
*   **Theme:** Inspirational / Motivational (Utilizing a warm and inviting color palette of soft peach, cream, and gentle teal accents).
*   **Font:** Pacifico (A friendly, cursive font from Google Fonts, chosen for its uplifting and personal feel).
*   **Tone of Voice:** Inspirational / Motivational

This results in a blog with a bright, optimistic, and encouraging feel that positions saving money as a powerful and positive life skill.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the inspirational theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid for a seamless experience on all screen sizes.
*   **Dependencies:** The only external resource is the "Pacifico" and "Source Sans Pro" fonts fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Features the latest inspirational stories
├── offers.html                 # A directory of weekly flyers, framed as opportunities
├── about.html                  # About Us page explaining our motivational mission
├── contact.html                # Contact page to share success stories
├── styles.css                  # All CSS styles for the website
├── article-woolworths-au.html  # Story about family wellness (AU)
├── article-costco-ca.html      # Story about long-term family goals (CA)
├── article-kaufland-de.html    # Story about culinary creativity (DE)
├── article-sainsburys-uk.html  # Story about quality of life (UK)
├── article-shoprite-us.html    # Story about financial empowerment (US)
├── article-shoprite-za.html    # Story about community and dreams (ZA)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding a new inspirational story is straightforward:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-story.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-costco-ca.html`) and paste it into your new file.
3.  **Update Head Content:** In the `<head>` section, update the `<title>` and `<meta>` description/keywords tags to reflect the new story's topic.
4.  **Update Article Header:** Change the `<h1>` to the new story's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word inspirational story, maintaining the motivational tone and language.
6.  **Update Sidebars:** Update the "Histoires Inspirantes" list in your new article's sidebar. It is also best practice to add a link to your new story in the sidebars of the *other* existing articles.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Histoires Récentes" section. Update the link, title, and excerpt to point to your new article file.
