# dogger

Code challenge I designed for hiring full stack candidates: a starter web app connecting dog owners with dog walkers, built with React and Django REST Framework. The interface is in Spanish.

![Dogger logo](client/src/assets/img/png/logo/dogger_logo.png)

## What it includes
- Home page with a navbar and a short description of the service
- Log in and sign up forms with client-side validation (Formik and Yup). They are not connected to the API yet
- Redux store persisted in the browser, and a dashboard route reserved for logged-in users (placeholder only)
- REST API code for dogs, dog sizes, schedules, walkers, and scheduled walks, plus Django admin configuration
- Design docs: site map, wireframes, and color palette in [docs](docs/README.md)

## Stack
- **Client:** React 16 (Create React App), Redux, React Router, styled-components, Formik, Yup
- **Server:** Python, Django, Django REST Framework, SQLite

## Run it locally
Client (requires Yarn):

```bash
cd client
yarn install
yarn start
```

On Node.js 17 or later, start it with `NODE_OPTIONS=--openssl-legacy-provider yarn start`, because Create React App 3 uses an older version of webpack.

Open http://localhost:3000

The server does not start as is, by design. See the notes below.

## Notes
This repository is a starting point for a code challenge, not a finished product. Some parts of the server were removed on purpose, so it fails to start until they are implemented.

## What candidates are asked to do
Reach as features as posible to create the MVP (expected) or more.
- Add roles and build their interfaces
- Add logic to connect dogs and walkers
- Add rules to avoid bad relations
- Manage users, as general view
