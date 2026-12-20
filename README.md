# Seminario app

React and TypeScript interface for browsing food products. The domain layer defines authentication and product models. Firebase adapters live in `src/infrastructure/firebase/`.

## Local development

Review `src/infrastructure/firebase/config/` and point the client at a test project. UI components for food categories, cards and dialogs are in `src/presentation/components/`.

```sh
npm ci
npm run dev
```

Run `npm run build` to check the production build locally.
