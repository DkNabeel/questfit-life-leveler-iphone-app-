# QuestFit — LevelUp Life

**Turn your real life into character progression.**

QuestFit is a fitness application that combines adaptive home workouts, daily quests, guided training, and RPG-inspired progression. It helps turn everyday fitness into a more engaging journey through goals, missions, XP, levels, skills, and streaks.

This repository is a continuation of the original QuestFit project, with a dedicated effort to develop a polished iPhone experience.

## Project & Contributors

QuestFit was originally developed by **[Munaz-new](https://github.com/Munaz-new)**. The original project established the application's core fitness experience and Android-focused implementation.

**[DkNabeel](https://github.com/DkNabeel)** is continuing the project in this fork, focusing on the iPhone edition: iOS compatibility, platform-specific integrations, interface refinement, and a modern iPhone-first design direction.

- **Original development:** [Munaz-new](https://github.com/Munaz-new)
- **iPhone development and redesign:** [DkNabeel](https://github.com/DkNabeel)

This is a collaborative continuation of the original work. Existing credits, licenses, and third-party notices remain applicable.

## iPhone Edition — Vision

The aim is not simply to make the existing application appear on an iPhone. The goal is to deliver an experience that feels thoughtfully designed for iOS.

The iPhone development roadmap includes:

- An iPhone-first interface with layouts that respect safe areas, screen sizes, and platform conventions.
- A refined **Liquid Glass-inspired** visual direction, using translucent materials, layered surfaces, depth, and restrained blur where appropriate.
- Native-feeling navigation, gestures, transitions, and animations.
- Carefully designed dashboards, workout flows, quests, and progress screens.
- iOS integrations where they provide meaningful value.
- Accessibility, responsiveness, performance, and consistency across the application.

Apple's current platform capabilities and Human Interface Guidelines will guide implementation decisions. Native APIs and third-party libraries will be evaluated for suitability rather than adopted blindly.

> **Development status:** The iPhone edition is an ongoing development effort. Features and integrations will be marked as complete only after they have been implemented and tested.

## Core Features

The existing application includes:

- **Lifestyle onboarding** — fitness goals, routines, available equipment, and motivation preferences.
- **Adaptive daily plans** — workout missions adjusted using local rules and activity history.
- **Guided workouts** — warmups, exercise sets, rest timers, and cooldowns.
- **RPG-style progression** — XP, levels, skills, achievements, and streaks.
- **Exercise library** — exercise information and demonstrations from supported media providers.
- **Progress Mirror** — on-device progress photos, measurements, and achievements.
- **Authentication** — email/password and Google sign-in through Supabase.
- **Responsive experience** — mobile navigation, themes, and web app support.

The adaptation engine is rule-based and runs locally; it does not require an external AI API key.

## Development Roadmap

Work is planned in focused phases to preserve existing functionality and make the iPhone experience reliable.

1. **Repository and iOS audit** — inspect the existing application, Xcode project, architecture, dependencies, and platform gaps.
2. **iPhone foundation** — establish the supported iOS build and runtime approach.
3. **Design system** — define iPhone typography, spacing, materials, colors, components, and Liquid Glass-inspired patterns.
4. **Dashboard and navigation** — refine the main experience and navigation for iPhone.
5. **Workouts and exercise library** — adapt training flows, timers, exercise details, and media.
6. **Quests and progression** — bring missions, XP, levels, skills, and streaks into the iPhone experience.
7. **Progress Mirror and account features** — review storage, authentication, backup, and sync behavior.
8. **iOS integrations** — evaluate and implement relevant native capabilities.
9. **Polish and validation** — accessibility, performance, device testing, and release preparation.

Each phase should begin with repository inspection and research using current official Apple documentation and relevant, maintained open-source references. Changes should be incremental, documented, and compatible with the existing architecture wherever practical.

## Technology

The existing web application uses:

- **Application:** React 19 and TypeScript
- **Framework and routing:** TanStack Start and TanStack Router
- **UI:** Tailwind CSS 4, Radix UI, and Lucide icons
- **Data and authentication:** Supabase and TanStack Query
- **Build and server:** Vite and Nitro
- **Charts:** Recharts

The repository also contains Android source material and an `ios/` Xcode project directory. Their current completeness, buildability, and feature parity must be assessed during the iOS audit. This repository is not a React Native or Expo application.

## Install QuestFit on Your Phone

### Android

For Android 7 or newer, download the signed APK from the original project's release asset:

[Download QuestFit APK](https://raw.githubusercontent.com/Munaz-new/questfit-life-leveler/main/downloads/QuestFit-1.17.apk)

Open the downloaded file on your Android device and follow the installation prompt. If Android requests permission, allow your browser or file manager to install apps. Online features and some exercise media require an internet connection.

Install over an existing compatible installation if you want to retain its guest progress. Android app storage is separate from browser storage.

### iPhone

The existing web version can be opened in Safari:

[Open QuestFit](https://questfit-life-leveler.vercel.app/)

To add the web app to the Home Screen, open Safari's **Share** menu, choose **Add to Home Screen**, and follow the prompts.

This Home Screen web-app option is separate from a native iOS app build. Native iPhone distribution requires a working iOS project, Xcode on macOS, and appropriate Apple signing.

## Getting Started — Web Development

### Requirements

- Node.js **22.12 or newer**
- npm
- A Supabase project for authentication and backend features

### Clone and install

```sh
git clone https://github.com/DkNabeel/questfit-life-leveler-iphone-app-.git
cd questfit-life-leveler-iphone-app-
npm ci
```

### Configure environment variables

Copy the example environment file:

```sh
cp .env.example .env
```

Configure the Supabase values:

```dotenv
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_PUBLISHABLE_KEY=your-publishable-key
```

The `VITE_` values are public configuration included in the browser build. The corresponding `SUPABASE_` values configure server-side access. Use a publishable key; never put a service-role or secret key in client-exposed variables. Local `.env` files are excluded from Git.

### Prepare Supabase

1. Apply the SQL files in [`supabase/migrations`](./supabase/migrations) in timestamp order, using the Supabase CLI or SQL Editor.
2. Configure email authentication and the project's Site URL.
3. To enable Google sign-in, configure the Google provider and its OAuth credentials in Supabase.
4. Register the callback URL shown by Supabase in the Google OAuth configuration.
5. Add the application's `/auth` URL to the allowed Supabase redirect URLs, including the local development URL when needed. For the Android system-browser sign-in flow, also allow `app.questfit.mobile://auth/callback`.

A new database requires its own migrations and configuration. Existing users, files, and application data are not transferred automatically.

### Run locally

```sh
npm run dev
```

Open the local URL printed by Vite and use that origin when configuring development authentication redirects.

## Development Commands

```sh
npm run dev        # Start the development server
npm run build      # Create the production build
npm run build:dev  # Build using development mode
npm run preview    # Preview the built application locally
npm run lint       # Run ESLint
npm run format     # Format the repository with Prettier
npx tsc --noEmit   # Check TypeScript types
```

## Project Structure

```text
android/                   Android manifest, resources, and build scripts
ios/                       iOS Xcode project (audit/build status to be verified)
public/                    App icons, web manifest, and static assets
src/
  components/              Application and shared UI components
  integrations/supabase/   Supabase clients, auth middleware, and types
  lib/leveluplife/
    assets/                Exercise media providers and asset handling
    day/                   Adaptive daily plans and history
    engine/                Workout generation and XP calculations
    exercises/             Exercise library and recommendations
    store.tsx              Application state and browser persistence
    progressMirror.ts      Progress photos and measurement access
  routes/                  File-based pages, layouts, and navigation
  server.ts                Server entry point
supabase/migrations/       Database and storage setup
vite.config.ts             Vite, TanStack Start, and Nitro configuration
```

## Data, Privacy, and Current Limitations

- Core application state, including XP, quests, and workout progress, is persisted in browser local storage. Do not assume all progress is synchronized between devices.
- Supabase provides account authentication and configured backend services.
- Guest mode supports onboarding, quests, workouts, and local progress. Progress Mirror can also be enabled in guest mode.
- Browser and Android application storage are separate.
- Some exercise media comes from external providers and requires an internet connection.
- A web app manifest is included; full offline operation is not implemented.
- Progress Mirror backups may contain private photos. Export a backup before uninstalling or clearing application storage, and keep backup files private.

## Deployment

Build the application:

```sh
npm ci
npm run build
```

The build creates Nitro output in `.output/`. Deploy that output to a compatible server host. For the default Node server output:

```sh
node .output/server/index.mjs
```

Set the public `VITE_SUPABASE_*` variables before building and the `SUPABASE_*` variables in the server environment. Update Supabase's Site URL and allowed redirects to match the production domain.

This application uses server functionality and should not be deployed as only a static folder. `npm run preview` is intended for local verification.

## Contributing

1. Create a branch for your change.
2. Keep changes focused and describe the resulting behavior.
3. Research current platform guidance before implementing platform-specific features.
4. Run relevant TypeScript checks, linting, and production builds when possible.
5. Open a pull request with a clear summary and verification details.

## Credits and License

QuestFit's original application work is credited to [Munaz-new](https://github.com/Munaz-new). This fork's iPhone development and redesign are led by [DkNabeel](https://github.com/DkNabeel).

The project is licensed under [GPL-3.0-only](./LICENSE). It is based on GymMane by InlitX. See [GymMane's additional terms](./public/gymmane/ADDITIONAL_TERMS.md) and [asset credits](./public/gymmane/CREDITS.md) for notices that apply to imported material. Third-party dependencies retain their own licenses.
