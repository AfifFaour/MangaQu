# MangaQu

A full-stack manga reading platform built with React, Node.js, Express, Sequelize, and MySQL.

[Live demo](https://afiffaour.github.io/MangaQu/) · [Source code](https://github.com/AfifFaour/MangaQu)

> The GitHub Pages deployment hosts the frontend. Features that depend on the backend, database, authentication, or external services require the production API to be available.

## Overview

MangaQu brings manga discovery, reading, and account management into one responsive application. It includes a dedicated chapter reader and administrative tools for managing users and manga content.

## Features

**Reader experience**
- Browse manga by latest releases, updates, genres, and types.
- Search titles and view detailed manga pages.
- Read chapters in a dedicated reader.
- Save favourites and track reading history.
- Manage a personal profile.

**Administration**
- Protected administrator routes.
- User and manga management.
- Chapter and content management.

## Technology

| Area | Stack |
|---|---|
| Frontend | React 19, React Router, Material UI, JavaScript, CSS |
| API | Node.js, Express |
| Data | MySQL, Sequelize |
| Authentication & security | JWT-related authentication, bcryptjs, validation and security middleware |
| Supporting services | Cloudinary, Redis, Nodemailer |
| Testing | Jest, Supertest |

## Architecture

```text
React application
      │
      │ HTTP / REST
      ▼
Express API
      │
      ├── Authentication and authorization
      ├── Validation and middleware
      └── Application logic
      │
      ▼
Sequelize ORM
      │
      ▼
MySQL
```

The frontend uses React Router for navigation and a service layer to communicate with the API.

## Run locally

### Requirements
- Node.js 16 or later
- npm
- MySQL
- Any external services required by your local configuration

### Setup

```bash
git clone https://github.com/AfifFaour/MangaQu.git
cd MangaQu
```

Install and start the frontend:

```bash
cd client
npm install
npm start
```

In a second terminal, install and start the backend:

```bash
cd server
npm install
npm run dev
```

### Configuration

Create the local environment configuration expected by the client and server. Configure the database and any required external services using your own credentials.

Never commit API keys, database passwords, JWT secrets, or production credentials. Check the package scripts and current server configuration before running optional migration or seed commands.

## Repository layout

```text
client/   React application, pages, components, hooks and styles
server/   Express API, database configuration and backend assets
```

## Project context

MangaQu was developed as a university senior project to practise full-stack application development, REST API integration, relational data modelling, authentication, responsive interface development, and deployment.

## Author

**Afif Faour** · [GitHub](https://github.com/AfifFaour)
