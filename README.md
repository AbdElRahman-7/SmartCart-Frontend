# SmartCart Frontend

A React and TypeScript frontend for an online shopping experience. The project uses a feature-oriented structure, with product pages and components grouped under `src/features/products`.

## Technology

- React 19 and TypeScript
- Vite 7 for development and production builds
- React Router 7
- Tailwind CSS 4
- ESLint 9

## Project structure

```
src/
├── assets/       # Static assets used by the application
├── environment/  # Environment configuration
├── features/
│   ├── common/   # Shared feature components
│   └── products/ # Product pages and components
├── services/     # Application services
├── utils/        # Shared utilities
├── App.jsx       # Application routes and shell
└── main.tsx      # Application entry point
public/           # Public static files
```

## Getting started

### Requirements

- Node.js (current LTS recommended)
- npm

### Install and run locally

```bash
npm install
npm run dev
```

Vite prints the local URL after the development server starts.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Contributing

Issues and pull requests are welcome. For a substantial change, open an issue first to discuss the approach. Run `npm run lint` and `npm run build` before submitting a pull request.

## License

No license file is currently included. Please contact the repository owner before reusing this project’s code.
