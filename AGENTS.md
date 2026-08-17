# Project: lifelog

## Tech Stack

### Frontend
- Framework: Vue 3
- Meta-framework: Nuxt 4.5
- Language: TypeScript
- Styling: Tailwind CSS 4.0 (via @nuxt/ui)
- UI Components: Nuxt UI
- Rich Text: Tiptap 3 (editors, markdown, code blocks, mentions, images, drag handles, bubble/floating menus, collaboration)

### Backend
- Runtime: Node.js
- Framework: Nuxt 4 (Vue SSR meta-framework)
- API style: [detect: TBD]

### Database
- Primary: [detect: TBD]
- ORM: [detect: TBD]
- Cache: [detect: TBD]

### Testing
- Unit: Vitest (with @vitest/coverage-v8)
- Component/Nuxt: Vitest + @vue/test-utils + happy-dom
- E2E: Playwright
- Projects: unit, nuxt, e2e

### Infrastructure
- Containerization: [detect: TBD]
- CI/CD: [detect: TBD]
- Hosting: [detect: TBD]

## Project Structure

```
lifelog/
├── app/              # Nuxt app directory (app.vue)
├── public/           # Static assets
├── test/             # Test files (unit, nuxt, e2e)
├── tests/            # Additional test files
├── coverage/         # Test coverage reports
├── .nuxt/            # Nuxt build output
├── node_modules/     # Dependencies
├── .gitignore        # Git ignore rules
├── .nuxtrc           # Nuxt runtime config
├── eslint.config.mjs # ESLint configuration
├── nuxt.config.ts    # Nuxt configuration
├── package.json      # Dependencies and scripts
├── playwright.config.ts # Playwright E2E config
├── tsconfig.json     # TypeScript configuration
└── vitest.config.ts  # Vitest test configuration
```

## Conventions

- **Nuxt 4 app dir structure**: `app/app.vue` as entry point
- **Testing**: Three-project Vitest setup (unit, nuxt, e2e)
- **Nuxt UI**: Used for consistent UI components with Tailwind
- **Tiptap 3**: Rich text editing with markdown support, code blocks, mentions, and collaboration features
- **TypeScript**: Strict type checking enabled

## Key Commands

- `bun run dev` — Start development server (uses Bun as package manager)
- `bun run build` — Production build
- `bun run preview` — Preview production build
- `bun run test` — Run all tests
- `bun run test:watch` — Run tests in watch mode
- `bun run test:coverage` — Run tests with coverage report
- `bun run test:unit` — Run unit tests only
- `bun run test:nuxt` — Run Nuxt/component tests only
- `bun run test:e2e` — Run E2E tests only

## Notes

- **Early stage project**: Minimal structure, only app.vue exists in app/ directory
- **Rich text focus**: Extensive Tiptap configuration suggests a note-taking or logging application with rich text editing capabilities
- **Package manager**: Using Bun (based on bun.lock presence)
- **Git**: Initialized but no remote configured
- **Testing-first approach**: Comprehensive test setup from project start