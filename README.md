# Fibre Migration Elements

## One-sentence benefit

Helps network teams coordinate reliable moves from copper lines to full-fibre services.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Fibre migration workspace](docs/screenshot.png)

## Main features

- See all fibre migration cases.
- Search by scenario, owner or status.
- Add a new plan.
- Move plans toward approval.
- Reuse the migration cards in different websites.

## Technology used

Lit Web Components run the screens and Spring Boot runs the shared service. The project uses TypeScript and Java.

## Installation instructions

Install Java 21, Maven and Node.js. Run `cd backend && mvn spring-boot:run` in one terminal. Run `npm ci && npm run dev` in another.

## Commercial licensing/contact

For commercial use or collaboration, contact Amitesh2022 through the GitHub profile.

## Business problem and users

Copper network retirement affects homes, businesses and public services. This product helps operators, local authorities and service teams plan safe fibre migrations.

## Key workflows

Review migrations, search for a scenario, add a migration case, assign an owner and move the plan through review to approval.

## Lit and Web Components highlights

The product is made from reusable parts that can work inside React, Vue, Angular or a normal website. Automated checks confirm that the reusable cards show the right information.

## Java backend highlights

The Java service lists, searches, creates and updates fibre migration cases. It checks incoming information, returns clear errors and provides a health check.

## Architecture and state flow

The reusable browser parts call the Java service. The service saves each plan and returns the latest information to every screen.

## Accessibility and responsive behaviour

The product uses normal buttons and fields, readable status text and layouts that fit narrow pages as well as large screens.

## Verification commands

`npm test`, `npm run build`, and `cd backend && mvn test package`.

## Project structure

`src` contains the reusable web parts, `backend` contains the Java service, and `docs` contains the screenshot and demo.

## Tradeoffs

Migration information is illustrative and stored in memory. A live product would use secure plans, network evidence and protected access.

## Roadmap

Add plan timelines, contact trees, evidence uploads, lessons learned and examples for other web frameworks.
