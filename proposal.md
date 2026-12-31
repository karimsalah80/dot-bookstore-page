
# Dot Bookstore: Website Overhaul Proposal

Author: [Karim Salah Ahmed] · Group [2] · 31 December 2026

## 1. Today's site

The current homepage is a static HTML page that contains an About Us section, a short book list, and a Coming Soon section.

The Lighthouse audit identified three findings:

- A missing meta description.
- A missing favicon that causes an HTTP 404 error.
- One long main-thread task lasting 96 ms.

The page is fast and accessible, but it does not provide a searchable catalogue or a working Notify Me service.

## 2. Lighthouse audit

The live homepage was tested using Chrome Lighthouse in Incognito mode with the Mobile configuration.

| Category | Score | Top finding | Proposed fix |
|---|---:|---|---|
| Performance | 100 | One long main-thread task lasting 96 ms, starting at 852 ms. Source: Unattributable. | Investigate using Chrome Performance tools and reduce unnecessary main-thread work. |
| Accessibility | 100 | No failed scored audits. | Maintain semantic HTML, readable contrast and accessible form labels. |
| Best Practices | 96 | favicon.ico returns HTTP 404. | Add a favicon file and reference it in index.html. |
| SEO | 90 | Missing meta description in index.html. | Add a descriptive meta tag inside the head element. |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Maintain a Mobile Performance score of at least 90 and a Largest Contentful Paint (LCP) of 2.5 seconds or less after adding new features.
- Maintain an Accessibility score of at least 95.
- Achieve an SEO score of 100.

## 4. Proposed site

- **About page:** A static page using HTML and CSS because its content does not change frequently.
- **Book catalogue:** A full-stack feature with search, filtering and updated book availability using an API and database.
- **Notify Me form:** A full-stack feature that collects customer email addresses and book preferences and stores them securely.

## 5. Tools

- HTML and CSS for page structure and responsive design.
- JavaScript for interactive features and form validation.
- Node.js and Express for the backend API.
- PostgreSQL for books and notification requests.
- Git and GitHub for version control and collaboration.
- GitHub Pages for hosting static pages.
- Chrome Lighthouse for website quality testing.

The backend API and database will require separate hosting.

## 6. Plan

- **Phase 1:** Improve the homepage, mobile layout, accessibility, SEO and favicon.
- **Phase 2:** Build the database, API and searchable book catalogue.
- **Phase 3:** Implement the Notify Me form, notification service and end-to-end testing.

This order creates a reliable foundation before introducing dynamic features and customer data.

## 7. How we work

Developers create separate branches for their tasks and commit their changes regularly. Each completed feature is submitted through a pull request for review. Review comments are addressed before merging. An assigned maintainer merges the reviewed changes into main after the required checks pass.

## 8. Risks

- **Performance degradation:** Adding large images and JavaScript may slow down the website. Compress images, limit unnecessary scripts and run Lighthouse regularly.
- **Customer data exposure:** Notification requests contain personal information. Use HTTPS, server-side validation and secure database access.

## Part A answers

### Question 1: Static site or full-stack web app?

A static website uses HTML and CSS to display content without requiring a backend or database. A full-stack web application includes a frontend, an API and a database to manage dynamic content and user requests. The About page should be static because its content does not change frequently. The book catalogue should be full-stack because customers need to search books and check updated availability. The Notify Me form also needs a backend and database to store customer requests and send notifications.

### Question 2: Lighthouse problems

The old website has a Performance score of 38 and an LCP of 7.8 seconds because of a large 2.4 MB hero image. This hurts mobile users, so the image should be resized and compressed. Low text contrast and missing alternative text hurt users with visual impairments, so the contrast should be improved and descriptive alt text added to book covers. The website also uses HTTP, which puts visitors' data at risk. HTTPS should be enabled to encrypt communication between the browser and the server.

### Question 3: Development plan and Git workflow

First, the team should improve the static pages, mobile layout, accessibility and security to create a reliable foundation. Second, the team should build the database, API and searchable book catalogue. Third, the team should implement the Notify Me feature because it depends on book availability and backend services. Each developer should work on a separate Git branch and submit changes through a GitHub pull request. Other developers should review the changes, request fixes when necessary and merge the approved work into main.
