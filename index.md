# Fuel-For-Thought

[![CI](https://github.com/fuel-for-thought/fuel-for-thought/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fuel-for-thought/fuel-for-thought/actions/workflows/ci.yml)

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
* [Community-Feedback](#community-feedback)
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

### M2 Version for user guide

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

### M3 version for user guide

#### Landing Page
![LP](./assets/mockups/LP.png)

Search for a dish or place near UH Mānoa, then narrow your results with filters such as Open now, Under $10, or Vegetarian. Use Sort by to order results by what matters to you, such as price or walking time. Select a place card to open its menu, hours, and directions.


#### Shop Page
![LP2](./assets/mockups/LP2.png)

Open a place page to check starting prices, distance from Campus Center, and meal plan acceptance where applicable. Switch between Walk, Bike, Drive, and Bus to see an estimated travel time, then select Get directions to plan your trip. Search or sort the menu to compare prices and nutrition, or use Save meal and Report price on individual items.

#### Community Page
![COM](./assets/mockups/COM.png)

Browse food finds shared by other UH students, search for a post or place, or narrow the feed with tags such as Budget and High protein. Use Popular places and Popular posts to discover recommendations, and select a post title to open its full discussion. When signed in, select New post to share a food find of your own.

#### Community Page Replies
![COM3](./assets/mockups/COM3.png)

Use Add a comment to join the discussion, or select the speech bubble under a comment to reply directly. Replies appear beneath the original comment and can be collapsed or expanded. Use Report to flag a comment or the trash icon to delete your own reply.

#### Posting Posts
![COM2](./assets/mockups/COM2.png)

From Community, select New post to review a meal. Choose a place from the suggestions or type it manually, then enter what you ordered and add details such as your rating, price, nutrition, or travel time. Include a photo or written tips if you like, and save a draft if you want to finish later.

#### Profile Features
![PROF](./assets/mockups/PROF.png)

Open My profile to update your username or upload a profile picture, then select Save changes. Use the menu on the right to change your password, revisit your posts and comments, resume drafts, find saved items, or review your goals.

#### Help
![HELP](./assets/mockups/HELP.png)

Select Help in the bottom-right corner to open step-by-step instructions for common tasks. Expand a topic to learn how to find food, write a review, reply to a comment, manage saved items and goals, or report a price. Select Close to return to the page you were using.

#### Goals
![GOALS](./assets/mockups/GOALS.png)

Enter your weekly food budget, choose a nutrition goal, and record any dietary needs and transportation options. The Your plan panel shows your estimated budget per meal and explains which preferences Find food can apply. Select Find food that fits to browse results using those criteria.

#### Contact Us
![CONTACT](./assets/mockups/CONTACT.png)

Use Contact us to report a price change, suggest a missing menu item, or tell the Fuel for Thought team about another issue. For a price change, choose the place, enter the item name as it appears on the menu, and enter the new price. Add any helpful details in the optional message field, then select Send.

## Team Contract
<a href="https://docs.google.com/document/d/e/2PACX-1vT1X-l-g6en61Bl6EDyLUo0cAefKqoeDVzzF8YXy68kyon3Q86qhM3s4A1r5FZ0BK-Ewbm1j6nWUIFG/pub" target="_blank" rel="noopener noreferrer">Click Me to Open Team Contract</a>

## Github-Organization
<a href="https://github.com/fuel-for-thought" target="_blank" rel="noopener noreferrer">Fuel-For-Thought Github Organization</a>

## Milestones 

Link For M1 - <a href="https://github.com/orgs/fuel-for-thought/projects/1" target="_blank" rel="noopener noreferrer">Milestone 1</a>

Link For M2 - <a href="https://github.com/orgs/fuel-for-thought/projects/4/views/1" target="_blank" rel="noopener noreferrer">Milestone 2</a>

Link For M3 - <a href="https://github.com/orgs/fuel-for-thought/projects/6" target="_blank" rel="noopener noreferrer">Milestone 3</a>

## Developer Guide
### Running Fuel for Thought locally
1. Install Node.js 24 and confirm your version. Open Terminal and run the command below. The output should start with v24.
   ```
   node --version
   ```
2. Clone the repository and install dependencies.
   ```
   git clone https://github.com/fuel-for-thought/fuel-for-thought.git
   cd fuel-for-thought
   npm ci
   ```
   In VS Code, choose File → Open Folder and select the cloned fuel-for-thought folder.
   
3. Connect a development PostgreSQL database. In VS Code, create .env.local next to package.json and add the following line. Replace the placeholder with the full connection string from your development database provider.
   ```
   DATABASE_URL="paste-your-development-postgresql-connection-string-here"
   ```
   
4. Build and start the development server.
   ```
   npm run build
   npm run dev
   ```
   Open http://localhost:3000. If port 3000 is in use, run PORT=3001 npm run dev and open http://localhost:3001.
   
### Making and testing changes
1. Create a branch for your GitHub issue. For issue "", run the following commands.
   ```
   git switch main
   git pull --ff-only
   git switch -c issue-42
   ```

3. Run the checks after editing the code.
   ```
   npm run build
   npm run lint
   npm test
   npx playwright install chromium
   npx playwright test
   ```
   
5. Open a pull request into main. Commit and push your changes. Review the Vercel preview and confirm that GitHub Actions passes before merging.
   
### Deploying the application
1. In Vercel, select Add New → Project and import the fuel-for-thought/fuel-for-thought GitHub repository.
2. Set the production branch to main. 
3. Open Settings → Environment Variables. Add DATABASE_URL and paste your production PostgreSQL connection string as its value. Select Production.
4. Deploy the project. 
5. Open the deployed URL and verify that Find food loads. Sign in with a test account, save a change in My goals, and reload the page to confirm it persisted.

## Development History
Milestone 1 — Planning and first deployment. The team defined Fuel for Thought around helping UH Mānoa students find affordable meals. We created paper mockups, published the project homepage, and deployed the initial website on Vercel.

Milestone 2 — Core features. We built Find food, added PostgreSQL-backed student accounts and saved goals, and introduced Community posts so students could share food recommendations.

Milestone 3 — Expanded data and student tools. We expanded the catalog to 34 dining locations and 694 menu items, added meal generation and travel options, and improved Community with structured reviews, replies, and helpful votes. We also added account settings, an in-site Help guide, and admin moderation, and expanded automated testing with Playwright and GitHub Actions.

## Community Feedback
### Student 1

Summary: The price filter helped the student find a lunch quickly in their budget range, but they wanted to sort by the price of the specific meal they could buy.

The student looked for lunch under $10 with about 25 minutes between classes, so they turned on Under $10 and Walk from campus. Showing one menu item per card helped them compare several places without reading full menus. They hesitated when a card showed both a featured item’s price and a lower From price, because they couldn’t immediately tell which item the lower price referred to. They opened Show more to check the other options, which worked but took an extra step when they were trying to decide quickly. They suggested showing the cheapest matching item first whenever the budget filter is active.

### Student 2
The student completed the review workflow, but wanted clearer confirmation that their draft was saved and where to find it again.

The student started a review by typing the restaurant name and selecting it from the suggestions. They found the meal name, rating, and price easy to enter, but paused at the nutrition fields because they didn’t know the calorie or protein counts. They saved the draft before adding a photo, then looked in My profile and reopened it from Drafts. Seeing their previous entries restored gave them confidence that they could start a review on campus and finish it later. They suggested marking optional fields more visibly and putting a View drafts shortcut in the save confirmation.

### Student 3
Summary: The student could follow the thread once they opened it, but the reply button made the reply action easy to miss.

The student opened a Community post and looked for a way to respond directly to another student’s comment. They initially noticed the main comment box and only recognized the speech bubble as the reply action after looking more closely. Once the form opened, the quoted excerpt made it clear who they were responding to, and the word counter helped them keep their response short. After posting, they could distinguish their indented reply from the main comments and collapse the thread to keep reading. They suggested adding a short Reply label on mobile, where hovering over the icon isn’t an option.

### Student 4
Summary: The student found their past activity and password settings but wanted the Help guide to take them directly to the relevant controls.

The student opened My profile, selected My comments, and clicked a previous comment to return to its discussion. They then found Change password in the profile menu and used the eye icon to check their typing before submitting. The section links helped them move between tasks without scrolling through the entire profile page. They also found the Help button easily and liked that each topic could expand separately, although they had to remember some of the steps after closing the guide. They suggested adding direct links to specific settings, such as Drafts and Change password, so they could jump straight from the instructions to the task.

### Student 5
Summary: The travel selector was easy to use, and the student wanted to know when the listed hours were last checked.

The student turned on Open now and looked for a place they could reach before their next commitment. The Open until label helped them rule out a spot that would close soon, while Hours unknown left them unsure whether the trip was worth it. On the place page, they switched from Walk to Bus and liked that the dropdown kept the page compact. They used Get directions to check the route and understood that the estimate on the site didn’t account for an exact bus departure. They suggested showing when the hours were last checked so they could judge whether to verify them before leaving.

## Team Members
- Miguel
- Herman
- Aaron
