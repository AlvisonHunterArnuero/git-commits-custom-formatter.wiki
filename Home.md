# Commits Formatter

## Overview
The Commits Formatter is a web application built with **Next.js 15**, **Tailwind CSS**, and **TypeScript**. It helps developers format Git commit messages following best practices, using predefined commit types with associated emojis.

![image](https://github.com/user-attachments/assets/37c26314-ed01-4e77-a66f-cc64dd80836d)

## Features
- Select a commit type from a predefined list with emojis.
- Input a target scope (e.g., `component`, `global`).
- Provide a commit description.
- Automatically generate a well-formatted commit message.
- Copy the formatted commit for use in version control.

## Technologies Used
- **Next.js 15** - Modern React framework for server-side rendering and static site generation.
- **Tailwind CSS** - Utility-first styling framework for fast UI development.
- **TypeScript** - Statically typed JavaScript for better code maintainability.

## How It Works
### Step 1: Select Commit Type
Users select a commit type from a dropdown. Each option consists of an emoji and a title that represents the type of change.

### Step 2: Enter Target Scope
Users enter the scope of the commit, specifying which part of the project the change affects (e.g., `component`, `global`).

### Step 3: Describe the Commit
Users provide a short description of the change.

### Step 4: Generate a Formatted Commit Message
The app combines the inputs into a structured commit message format:
```
<emoji> <commit type> - (<scope>): <commit description>
```
Example:
```
✨ Introduce new features - (global): Added dark mode support
```

## Components
### InputWithLabel Component
To ensure reusability, an `InputWithLabel` component has been created. This component standardizes form inputs across the application by accepting various props for customization.

## Installation & Usage
### Clone the Repository
```sh
git clone https://github.com/AlvisonHunterArnuero/git-commits-custom-formatter.git
cd commits-formatter
```

### Install Dependencies
```sh
yarn install  # or npm install
```

### Run the Application
```sh
yarn dev  # or npm run dev
```

### Deployment
This app is ready for deployment using platforms like **Vercel**, **Netlify**, or any other Next.js-compatible hosting provider.

## Contribution
Contributions are welcome! Feel free to open issues or submit pull requests for improvements.

## License
MIT License - Open-source project, free to use and modify.

---
This documentation serves as a GitHub wiki page for the project, providing all necessary details for setup, usage, and contribution.


