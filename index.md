# Fuel-For-Thought

## Table of contents

* [Description](#description)
* [Deployment](#deployment)
* [Goals](#goals)
* [Overview](#overview)
* [Mockup-Pages](#mockup-pages)
* [User-Guide](#user-guide)
* [Team-Contract](#team-contract)
* [Github-Organization](#github-organization)
* [Milestones](#milestones)
* [Developer-Guide](#developer-guide)
* [Team-Members](#team-members)

## Description

The Fuel-For-Thought website helps college students at The University of Hawaii at Manoa find meals that fit their budget, dietary needs, fitness goals, and transportation options. Students can discover options from restaurants, grocery stores, and campus dining, then compare prices, nutrition information, and travel distance before deciding where to eat. Students who sign in with a UH email address can also share recommendations, rate meals, and save their favorite finds.

## Deployment

<a href="https://fuel-for-thought.vercel.app/">Fuel-For-Thought Vercel</a>

Link to the Fuel-For-Thought Vercel

## Goals

- Make affordable meals easier to find. Let students search within their budget and compare prices across restaurants, grocery stores, and campus dining options.

- Help students find meals that fit their dietary needs. Let students filter by preferences and restrictions, such as vegan options, and view calories and ingredients when available.

- Show students which options they can reach. Use travel distance and available transportation options to surface practical choices for students who walk, take the bus, or drive.

- Build a safe student-led interactive community. Give signed-in students a place to post meal recommendations, write reviews, and rate options so others can decide what’s worth trying.

## Overview

The application will use several technologies covered in ICS 314, including the following.

- React for building interactive components such as meal listings, search filters, and review forms.

- React Bootstrap for designing responsive page layouts, navigation, and meal cards.

- PostgreSQL for storing user accounts, vendors, meals, reviews, and favorites, along with the relationships between them.

- VS Code, ESLint, and GitHub for writing code, checking coding standards, collaborating on changes, and tracking milestone tasks.

The application will also demonstrate several design concepts.

- Related database tables that connect meals to vendors, reviews to their authors, and favorite meals to the users who saved them.

- A public browse page where students can filter meals by price or dietary preference and compare nutrition information and distance.

- Account registration and sign-in pages that give students access to posting, reviewing, and saving meals.

- Role-based permissions that let visitors browse listings, signed-in students contribute, and administrators moderate posts.

## Mockup-Pages

### Early Designs and Drafts

<iframe src="./Mockups.pdf" title="Fuel for Thought website mockups" width="100%" height="650"></iframe>

[Open the mockup PDF](./Mockups.pdf)

The landing page introduces Fuel for Thought and gives students a place to get started, while the Goals page lets them save their weekly food budget, nutrition goals, dietary needs, and transportation options. The search page displays nearby restaurants, grocery stores, and campus dining options alongside a map so students can compare prices and distances. The Community Dashboard lets students share and rate food recommendations and filter posts for budget-friendly, high-protein, or low-calorie options.

### Application and Integration

#### Community

![Community feed with a search box, category filters, and student reviews](./assets/mockups/community.png)

The Community page lets students search sample food recommendations, filter by budget or dietary tags, and see the week’s most helpful posts.

#### My goals

![Budget and preference form beside the Your plan summary](./assets/mockups/my-goals.png)

The My goals mockup lets students set a weekly budget, nutrition goals, dietary needs, and travel preferences. The plan panel shows the estimated cost per meal as they make changes.

#### Mānoa Poke Stop: Place details

![Mānoa Poke Stop menu, travel details, student review, and illustrated map](./assets/mockups/place-details.png)

The Place details mockup shows how students can compare sample prices and nutrition, check travel time from campus, and read a student review before choosing where to eat.

#### Sign in

![Student sign-in form with an email field and a guest browsing link](./assets/mockups/sign-in.png)

The Sign in page is where students sign in with their UH email. Anyone can also browse the Community page as a guest.

## User Guide

#### Find food
![Location](./assets/mockups/Landing.png)

Search for a meal or place near UH Mānoa. Use filters like Under $10, Walk from campus, Vegetarian, or High protein to narrow your results. Use Sort by to compare options, then click a meal card to see the place’s menu and details.

#### Community
![Community](./assets/mockups/Post.png)
Browse food tips from other students, or use the search box and filters to find posts that interest you. After signing in, click New post, enter a title and message, then select Publish post to share a recommendation or ask a question. Click Save post to bookmark a discussion and revisit it from your profile.

#### Location details
![Location](./assets/mockups/Location.png)
Open a place from Find food to see its menu, listed prices, and estimated walking time from Campus Center. Use Walking directions or Open in OpenStreetMap to plan your trip. If you paid a different amount, sign in and click Report price next to the item to share what you paid.

#### My goals
![Goals](./assets/mockups/Goals.png)
Enter your weekly food budget, choose a nutrition goal, and select any dietary needs. Choose how you get around and use the slider to set the longest trip you’re willing to make. The Your plan panel estimates your budget per meal as you make changes. Click Save goals to keep your preferences in your account.

#### My profile
![Profile](./assets/mockups/Profile.png)
After signing in, click the profile circle in the top-right corner to open your account. Edit your username or choose a new profile picture, then click Save changes. Use Saved posts to revisit Community discussions you’ve bookmarked. To permanently close your account, select Delete my account and confirm with your current password.




## Team Contract
<a href="https://docs.google.com/document/d/e/2PACX-1vT1X-l-g6en61Bl6EDyLUo0cAefKqoeDVzzF8YXy68kyon3Q86qhM3s4A1r5FZ0BK-Ewbm1j6nWUIFG/pub" target="_blank" rel="noopener noreferrer">Click Me to Open Team Contract</a>

## Github-Organization
<a href="https://github.com/fuel-for-thought" target="_blank" rel="noopener noreferrer">Fuel-For-Thought Github Organization</a>

## Milestones 

Link For M1 - <a href="https://github.com/orgs/fuel-for-thought/projects/1" target="_blank" rel="noopener noreferrer">Milestone 1</a>

Link For M2 - <a href="https://github.com/orgs/fuel-for-thought/projects/4/views/1" target="_blank" rel="noopener noreferrer">Milestone 2</a>

Link For M3 - <a href="https://github.com/orgs/fuel-for-thought/projects/6" target="_blank" rel="noopener noreferrer">Milestone 3</a>

## Developer Guide
Clone the Fuel for Thought source repository and open the project folder in VS Code. Use Node.js 24 and run npm ci in the project terminal to install dependencies. To test accounts, goals, and Community posts locally, add your development PostgreSQL connection string as DATABASE_URL in .env.local. Run npm run build followed by npm run dev, then open localhost:3000. Make changes on a branch named for your GitHub issue, run npm run build and npm test, and open a pull request for review.
