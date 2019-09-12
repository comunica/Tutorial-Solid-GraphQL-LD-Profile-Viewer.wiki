This is a tutorial on how to build a simple [Solid](https://solid.inrupt.com/) app using [GraphQL-LD](https://github.com/rubensworks/graphql-ld.js).

Concretely, this tutorial explains how to build a Solid profile viewer in React using the [GraphQL-LD Solid React Components](https://github.com/rubensworks/solid-react-graphql-ld.js).

The final version of the profile viewer can be found on https://comunica.github.io/Tutorial-Solid-GraphQL-LD-Profile-Viewer/, and the full source code of this app is available at https://github.com/comunica/Tutorial-Solid-GraphQL-LD-Profile-Viewer.

_This profile viewer is equivalent to the [LDflex-based profile viewer](https://github.com/solid/profile-viewer-react/), but this time built using GraphQL-LD._

## Requirements

You will need the following to follow this tutorial:

* [git](https://git-scm.com/)
* [Node.js](https://nodejs.org/en/) (version 10.0 or higher)
* Any kind of editor that be used to edit JavaScript files.
* Any modern Web browser

## Steps

1. [Creating a React app](#1-creating-a-solid-account)
2. [Enabling Authentication](#2-enabling-authentication)
3. [Viewing Profile](#3-viewing-profile)
4. [Linking Friends](#4-linking-friends)

### 1. Creating a React app

Initializing a React project is very easy.
Assuming you have Node.js installed, you can execute the following command:

```bash
npx create-react-app profile-viewer-graphql-ld
```

This will create an npm project in the `profile-viewer-graphql-ld` directory with all the required dependencies, and it install them.

After that, you can enter the directory and start a live development Webserver to look at the newly initialized app:

```bash
cd profile-viewer-graphql-ld
npm start # or yarn start 
```

This should open a new tab in your browser for http://localhost:3000/.
If you see a spinning React icon, then everything is working as intended.

### 2. Enabling Authentication

TODO

### 3. Viewing Profile

TODO

### 4. Linking Friends

TODO