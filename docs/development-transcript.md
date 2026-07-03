# Career Pathfinder Development Transcript

This document is a curated, publication-safe record of the collaboration that produced the Career Pathfinder prototype. It preserves the project requirements, decisions, revisions, and Git milestones while omitting authentication codes, personal filesystem paths, generated credentials, and internal tool output.

## Project overview

The goal was to create a beginner-friendly front-end application that helps students:

- Record their academic background, skills, values, experience, interests, and preferred locations.
- Explore several transparent, evidence-based career suggestions without presenting them as limits.
- Save or dismiss career paths.
- Research example employers related to their interests and locations.
- Manually track job opportunities and application progress.
- Keep all information after refreshing by using browser `localStorage`.

The finished prototype uses plain HTML, CSS, and JavaScript. It does not require a framework, build process, database, or backend.

## Development conversation

### 1. Initial prototype request

**User:** Build a Career Exploration and Job Application Tracker for students using HTML, CSS, and JavaScript. Include a student profile, evidence-based career recommendations, saved and dismissed recommendations, and a manual application tracker. Store the application state in `localStorage` and include at least ten sample career roles.

**Implementation outcome:** The first working prototype introduced three main sections:

1. **Student Profile** — name, industries, degree, major, technical and soft skills, workplace values, previous experience, and desired locations.
2. **Career Recommendations** — three diversified role suggestions, match levels, explanations, matched skills, skills to explore, next steps, alternative titles, and profile-based evidence.
3. **Application Tracker** — add, edit, delete, search, filter, and update the status of opportunities.

The initial career library included roles such as Data Analyst, Business Analyst, UX Researcher, Marketing Coordinator, Human Resources Coordinator, Project Coordinator, Software Developer, Cybersecurity Analyst, Financial Analyst, and Public Health Program Assistant.

### 2. Numeric match-score revision

**User:** Keep the match score in the recommendation logic, but do not show the number because a lower percentage may discourage students.

**Decision:** Numeric scores remain part of the internal ranking model but were removed from all student-facing recommendation and saved-role cards. Students see supportive labels such as **Strong Match**, **Good Match**, and **Possible Match** instead.

### 3. Employer research section

**User:** Add example companies and organizations that students can research based on their suggested roles and preferred locations.

**Implementation outcome:** An **Employers to Research** section was added to the Explore page. It:

- Displays six tailored organizations.
- Includes a short explanation of why each organization may be relevant.
- Adds location context.
- Links to official career websites.
- Lets students send an employer directly into the application tracker with **Track interest**.
- Clearly explains that the cards are examples rather than claims of current openings.

### 4. Industry-first employer matching

**User:** Employer suggestions should update with the profile and be driven more strongly by the student’s industries of interest. For example, an interest in Art & Culture should produce relevant organizations.

**Decision:** Industry preference became the strongest employer-ranking signal. Desired location became a secondary signal, followed by the recommended career families.

Industry normalization was expanded to recognize related language, including:

- Art & Culture
- Arts and Culture
- Curation and curatorial work
- Museums and museum history
- Galleries
- Performing arts
- Theatre and music

The employer library was expanded with cultural institutions including The Museum of Modern Art, The Metropolitan Museum of Art, Brooklyn Museum, Smithsonian Institution, Lincoln Center, Sotheby’s, Carnegie Hall, and The Getty. Healthcare examples were also expanded so direct industry matches do not need to be padded with unrelated role-based employers.

### 5. GitHub preparation

**User:** Prepare the local project for GitHub, identify its framework, create an appropriate `.gitignore`, and ensure secrets will not be committed.

**Implementation outcome:** The project was identified as a dependency-free vanilla HTML/CSS/JavaScript application. A `.gitignore` was added for:

- `.env` files and local secrets
- Private keys and certificates
- Dependency directories
- Generated builds and coverage
- Logs and temporary files
- Editor and operating-system metadata

A filename and source scan found no environment files, key files, or common embedded-secret patterns.

### 6. Repository initialization and first commit

**User:** Initialize the folder as a Git repository and prepare the first commit.

**Implementation outcome:** The repository was initialized on the `main` branch. The application files and `.gitignore` were staged.

**User:** Create the commit with the message `Initial career explorer prototype`.

**Implementation outcome:** The root commit was created successfully:

```text
a89abb9 Initial career explorer prototype
```

### 7. GitHub connection and push

**User:** Connect the local repository to `https://github.com/jl6545/careerPathfinders.git` as `origin` and push `main`.

**Implementation outcome:** The remote was added. GitHub authentication was completed through the official CLI browser/device flow using HTTPS, and the local `main` branch was pushed successfully. The branch now tracks `origin/main`.

### 8. Publishing this transcript

**User:** House the development transcript at:

```text
docs/
└── development-transcript.md
```

**Implementation outcome:** This curated transcript was created in that location.

## Notable product principles

- **Student autonomy:** Career suggestions are starting points, not declarations of what a student can or cannot pursue.
- **Transparent evidence:** Every recommendation explains the profile signals that caused it to surface.
- **Encouraging presentation:** Internal numeric scores support ranking but are not displayed to students.
- **Recommendation diversity:** The app avoids presenting several near-identical job titles as separate paths.
- **Transferable experience:** Class projects, volunteer work, and nontraditional experience can contribute to a recommendation.
- **Privacy by default:** Profile and application data remain in the student’s browser.
- **Honest employer examples:** Employer cards are research prompts, not representations of live vacancies.

## Current project structure

```text
.
├── .gitignore
├── docs/
│   └── development-transcript.md
├── index.html
├── script.js
└── styles.css
```

## Repository

[github.com/jl6545/careerPathfinders](https://github.com/jl6545/careerPathfinders)

