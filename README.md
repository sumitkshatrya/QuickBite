# QuickBite — Food Ordering Platform

React client and Express API for food ordering. Server routes cover authentication, foods, orders, restaurants, users and uploads; MongoDB and Cloudinary dependencies support data and media workflows.

## Project structure

- `client/` — Client application
- `server/` — Server-side application

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/QuickBite.git
cd QuickBite
```
### server


```bash
cd server
npm install
npm run dev
```
Run this component in its own terminal from the repository root.

### client


```bash
cd client
npm install
npm run dev
```
Run this component in its own terminal from the repository root.

Available checks: `npm run build`, `npm run preview`.

### Configuration

Before starting the application, create local environment files from the checked-in placeholder templates (run from the repository root in Git Bash):

```bash
cp client/.env.example client/.env
cp server/.env.example server/.env
```

On Windows PowerShell, use `Copy-Item` instead of `cp`. Fill the local files with your own development configuration. Set the equivalent environment variables in the deployment provider's environment/secret settings before deploying. Do not commit `.env` files or paste real credentials into documentation. Browser-exposed `VITE_` variables should contain public configuration only, never server secrets.

## Technology

`react` · `react-router-dom` · `vite` · `express` · `mongoose` · `cloudinary` · `@reduxjs/toolkit` · `tailwindcss` · `jsonwebtoken`

## Verification

Use test data to browse restaurants and foods, create an order and check auth and upload behavior. Configure only local or sandbox services.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
