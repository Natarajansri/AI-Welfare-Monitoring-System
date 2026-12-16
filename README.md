# Welfare Monitor

A web application for monitoring and tracking welfare data, built with React, TypeScript and Vite.

<!-- TODO: add a screenshot or GIF of the app here -->
<!-- ![Welfare Monitor screenshot](docs/screenshot.png) -->

## Features

<!-- TODO: replace with your real features -->

- Fast development with Vite and hot module replacement (HMR)
- Fully typed codebase with TypeScript
- Linting with ESLint (React Hooks and React Refresh rules included)
- Production-ready build output

## Tech Stack

| Area       | Tool                                               |
|------------|----------------------------------------------------|
| UI         | [React 19](https://react.dev)                      |
| Language   | [TypeScript](https://www.typescriptlang.org)       |
| Build tool | [Vite](https://vite.dev)                           |
| Linting    | [ESLint](https://eslint.org) + typescript-eslint   |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) 20.19+ (or 22.12+)
- npm (included with Node.js)

### Installation

```bash
git clone https://github.com/<your-username>/welfare-monitor.git
cd welfare-monitor
npm install
```

### Run in development

```bash
npm run dev
```

Then open the URL shown in your terminal (usually http://localhost:5173).

### Build for production

```bash
npm run build
```

The output is written to the `dist/` folder. To preview the production build locally:

```bash
npm run preview
```

## Available Scripts

| Command           | Description                                  |
|-------------------|----------------------------------------------|
| `npm run dev`     | Start the Vite dev server with HMR           |
| `npm run build`   | Type-check with `tsc -b` and build with Vite |
| `npm run lint`    | Run ESLint across the project                |
| `npm run preview` | Serve the production build locally           |

## Project Structure

```text
welfare-monitor/
|-- public/               Static assets (favicon, etc.)
|-- src/                  Application source code
|   `-- main.tsx          App entry point
|-- index.html            HTML entry
|-- vite.config.ts        Vite configuration
|-- eslint.config.js      ESLint configuration
|-- tsconfig.json         TypeScript project references
|-- tsconfig.app.json     TypeScript config for the app
`-- tsconfig.node.json    TypeScript config for tooling
```

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

Please run `npm run lint` and `npm run build` before submitting.

## License

<!-- TODO: choose a license and add a LICENSE file -->

This project is licensed under the [MIT License](LICENSE).
