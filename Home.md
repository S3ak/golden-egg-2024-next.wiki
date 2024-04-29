# FED Golden Egg 12/06/2024 | Internal

# Summary

This document outlines all the working parts of the Golden egg website project. This document contains all the links and reference s related to the project.

## Project leads

Monde Sineke: [[nkululeko.sineke@noroff.no](mailto:nkululeko.sineke@noroff.no)](mailto:nkululeko.sineke@noroff.no) - Technical lead
Bent Kjetil Laerum: [[bent.kjetil.laerum@noroff.no](mailto:bent.kjetil.laerum@noroff.no)](mailto:bent.kjetil.laerum@noroff.no) - Event lead
Emily Mellem: [[emily.mellem@noroff.no](mailto:emily.mellem@noroff.no)](mailto:emily.mellem@noroff.no) - Design lead

## Resources

- [[Teams Comms Channel](https://teams.microsoft.com/l/team/19%3AHURwgYManPYaRIbUv2NhwN_FfpViUXbDLBPLI4WXq6E1%40thread.tacv2/conversations?groupId=07e86d50-1d64-47cf-b2ee-ad77868a3588&tenantId=849aef27-5aa9-4c40-a7ad-38cf10c2f3fb)](https://teams.microsoft.com/l/team/19%3AHURwgYManPYaRIbUv2NhwN_FfpViUXbDLBPLI4WXq6E1%40thread.tacv2/conversations?groupId=07e86d50-1d64-47cf-b2ee-ad77868a3588&tenantId=849aef27-5aa9-4c40-a7ad-38cf10c2f3fb)
- Design Spec (TODO: Emily)
- [[Code Repo](https://github.com/S3ak/golden-egg-2024-next)](https://github.com/S3ak/golden-egg-2024-next)
- [[Production deploy](https://golden-egg-2024.vercel.app/)](https://golden-egg-2024.vercel.app/)
- [[Staging deploy](http://staging-golden-egg-2024.vercel.app/)](http://staging-golden-egg-2024.vercel.app)
- [[Deployment Dashboard](https://vercel.com/seak/golden-egg-2024-next)](https://vercel.com/seak/golden-egg-2024-next)
- Analytics dashboard (TODO: Mo)
- [[Last years website](https://golden-egg.vercel.app/)](https://golden-egg.vercel.app/)
- L[[ast year code repo](https://github.com/S3ak/golden-egg-2024-next/wiki/github.com/Noroff-Fagskole/golden-egg)](github.com/Noroff-Fagskole/golden-egg)

# Table of Contents

# **Golden Egg 2024: Celebrating Student Talent**

Welcome to the Golden Egg 2024, the prestigious awards ceremony where we celebrate the outstanding talent and creativity of Noroff students from across Norway. This annual event is the culmination of a year of hard work and dedication, showcasing the diverse range of skills and achievements within our community.

### **About the Awards:**

The Golden Egg is a student-led awards show designed to recognize and honor the achievements of Noroff students. It's a unique opportunity for students to showcase their work to a wider audience, receive valuable feedback from judges, and potentially win exciting prizes. Whether you're a budding designer, developer, filmmaker, or artist, the Golden Egg is your chance to shine!

### **Why Participate:**

Participating in the Golden Egg awards offers numerous benefits for students. It's an excellent opportunity to gain recognition for your work, build your portfolio or resume, and stand out in job interviews. Don't miss your chance to be part of this prestigious event and celebrate your accomplishments with fellow students.

### **Event Details:**

The Golden Egg 2024 will take place at four different Noroff campuses across Norway on the 12 June:

- Oslo
- Bergen
- Kristiansand
- Stavanger

Be sure to mark your calendars and grab your tickets early to secure your spot at this unforgettable event!

### Oslo Info TBC (TODO: BK)

Date: 14.06.2024

Time: 18:00 - 22:00

Location: Wallmans Oslo, Mølleparken, Oslo, Norge

Registration Deadline: 14.06.2023

Admission: Free for students of Noroff, 150kr for guests

### **How to Participate:**

To participate in the Golden Egg awards, simply submit your work for consideration using the Microsoft Teams form provided. Whether it's a design project, coding assignment, film production, or any other creative endeavor, we want to see what you've been working on!

### **Contact Information:**

For any inquiries or assistance regarding the Golden Egg awards, please contact Noroff Education AS at the following:

Noroff Education AS
Tordenskjoldsgate 9
4612 Kristiansand S
Phone: +47 38 00 00 00
Email: [[utdanning@noroff.no](mailto:utdanning@noroff.no)](mailto:utdanning@noroff.no)

---

## Project Milestones

1. Brief
2. Website design
3. Website staging deploy
4. Analytics setup
5. Booking integration
6. Website production deploy

## Tech Stack

- Next.js: A React framework for production - it gives you the best developer experience with all the features you need for production such as hybrid static & server rendering, TypeScript support, smart bundling, route pre-fetching, and more.
- TypeScript: An open-source language which builds on JavaScript, one of the world’s most used tools, by adding static type definitions.
- Tailwind CSS: A utility-first CSS framework for rapidly building custom designs, offering low-level utility classes that let you build completely custom designs without ever leaving your HTML.
- Framer Motion: A production-ready motion library for React. It's used for animations and transitions within your React applications.
- Storybook: An open-source tool for developing UI components in isolation for React, Vue, Angular, and more. It makes building stunning UIs organized and efficient.
- Cypress: A next generation front-end testing tool built for the modern web, it provides better, faster, and more reliable testing for anything that runs in a browser.
- Luxon: A powerful, modern, and friendly wrapper for JavaScript dates and times, making it easier to work with dates and times in JavaScript.
- React Hook Form: A performant, flexible and extensible forms with easy-to-use validation for React applications.
- React Icons: It includes popular icons for React applications, using ES6 imports that allows you to include only the icons that your project is using.
- Vercel Deployment: Vercel is a cloud platform for static sites and Serverless Functions that fits perfectly with your workflow. It enables developers to host Jamstack websites and web services that deploy instantly, scale automatically, and requires no supervision, all with no configuration.
- [[Prettier](https://prettier.io/)](https://prettier.io/) - An opinionated code formatter
- [[Eslint](https://eslint.org/)](https://eslint.org/) - Find and fix problems in your JavaScript code

## Deployment

Your deployment is done via static hosting provider called Vercel.

### Environments

There are two environments for the website. There is a staging deploy for the internal team to review and experiment with changes to the website. The production website is the publicly visible website for end users.

- Staging
- Production

## Important dates

Golden Egg Event: 12 June 2024

## Minimum Acceptance Criteria

- The end user can view the date and details of the awards ceremony
- The end user can purchase a ticket for the show
- The end user can nominate their work for an award
- The end user can upload their work for nomination
- The end user can view previous winners
- The end user can view a slideshow of past events

Don't miss this opportunity to showcase your talent and celebrate your achievements at the Golden Egg 2024 awards ceremony! We look forward to seeing you there

# Design Brief

## Deliverables:

- 1x Mobile (320px) design Mockup
- 1x Desktop (1080px) website Mockup
- Design tokens

## Optional deliverables

- Low fidelity design (Figma)
- Design Prototype
- Mood board

The design should consist of the following components;

- About Section
- Contact Section
- Add to calendar button
- Ticket Form
- Former Winners list
- Nominate Form
- Registration countdown

## **Restrictions**

Please only use icons avalible in this React library: