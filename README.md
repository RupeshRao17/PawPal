# PawPal 🐾

PawPal is a mobile pet care and adoption application built with React Native, Expo and Supabase. It brings pet health management, adoption discovery and community conversations together in one place.

Developed as an MCA mini-project at SIES College of Management Studies, University of Mumbai (2025–2027 batch).

## Features

- **Authentication:** Email/password registration, sign-in, profile management and password reset.
- **Pet management:** Add, edit and manage pets with photos and personal details.
- **Health tracker:** Record vaccinations, medications and weight; identify overdue vaccinations.
- **Adoption:** Create listings with photos and medical history, browse and search pets, filter by species and save favourites.
- **Messaging:** Private adoption inquiries and real-time community conversations with paginated message history.
- **Breed guide:** Educational information about common pet breeds.
- **Shelter profiles:** View listings and adoption information.

## Screenshots

| Authentication | Discover | My Pets |
| :---: | :---: | :---: |
| <img src="docs/screenshots/authentication.webp" width="250" alt="Sign up and sign in screens"> | <img src="docs/screenshots/discover.webp" width="180" alt="Adoption discovery screen"> | <img src="docs/screenshots/my-pets.webp" width="180" alt="My Pets screen"> |

| List for Adoption | Adoption Details Form | Communities |
| :---: | :---: | :---: |
| <img src="docs/screenshots/list-adoption.webp" width="180" alt="Adoption listing form"> | <img src="docs/screenshots/list-adoption-details.webp" width="180" alt="Medical history and vaccination fields"> | <img src="docs/screenshots/communities.webp" width="180" alt="Community rooms"> |

## Tech Stack

| Layer | Technology |
| --- | --- |
| Mobile | React Native 0.81.5, Expo SDK 54, React 19 |
| Language | TypeScript |
| Navigation | Expo Router |
| UI | React Native Paper |
| Backend | Supabase, PostgreSQL |
| Authentication | Supabase Auth, Expo SecureStore |
| Storage and messaging | Supabase Storage, Supabase Realtime |
| State management and validation | Zustand, Zod |

## Architecture

```mermaid
flowchart TD
    A[Expo / React Native screens] --> B[Zustand stores and services]
    B --> C[Supabase client]
    C --> D[Auth]
    C --> E[PostgreSQL and RLS]
    C --> F[Storage]
    C --> G[Realtime]
```

## Getting Started

### Prerequisites

- Node.js 20.19.4 or newer compatible LTS release and npm
- A Supabase project
- Expo Go compatible with SDK 54, or an Android emulator / development build

### Installation

```bash
git clone https://github.com/RupeshRao17/PawPal.git
cd PawPal
npm ci
```

Copy `.env.example` to `.env` and replace the placeholders with your Supabase project URL and public anon key. Never use a service-role key or private API secret in an Expo public environment variable.

### Backend setup

1. Create a Supabase project and enable email/password authentication.
2. Review and execute `supabase-schema.sql` in the SQL Editor of a fresh project.
3. Verify the `pet-photos` and `avatars` storage buckets and their access policies.
4. Enable Realtime for the `messages` table and review Row Level Security policies before exposing the backend to users.
5. **Schema limitation:** The bundled SQL is a baseline and does not define all tables referenced by the current app, including `communities`, `community_members` and `saved_listings`. The corresponding migrations, seed data and policies must be supplied from the original backend before these features can work on a fresh project. Verify column compatibility and private chat access as well.

### Run the app

```bash
npx expo start
```

Scan the QR code with a compatible Expo Go installation or press `a` for an Android emulator. On macOS, an iOS simulator can be launched with `i`.

### Android preview build

```bash
npx eas-cli login
npx eas-cli build --platform android --profile preview
```

An Expo account and appropriate EAS project configuration are required.

## Project Structure

```text
PawPal/
├── app/                    # Expo Router screens and layouts
│   ├── (auth)/             # Authentication screens
│   └── (tabs)/             # Main application screens
├── assets/                 # App assets
├── docs/screenshots/       # Application screenshots
├── src/
│   ├── components/         # Reusable UI components
│   ├── lib/                # Supabase client
│   ├── services/           # Backend operations
│   ├── stores/             # Zustand state management
│   ├── theme/              # Colours, spacing and typography
│   └── types/              # Type definitions
├── supabase-schema.sql     # Baseline database schema
├── .env.example            # Environment configuration template
├── app.json                # Expo configuration
└── eas.json                # Build profiles
```

## Future Enhancements

Push notifications, veterinary appointment booking improvements, offline support, GPS-based adoption discovery, weight trend charts and multilingual support.

## Project Team

| Name | Roll Number |
| --- | --- |
| Rupesh Rao | MCA25092 |
| Ramchandran Yadav | MCA25091 |
| Prerna Panda | MCA25089 |

**Project Guide:** Prof. Pankaj Raibagkar  
**Institution:** SIES College of Management Studies, Nerul, Navi Mumbai
