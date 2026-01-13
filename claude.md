# Typing Practice App

## Overview

A typing practice application that supports all characters (alphabet, numbers, and symbols) with customizable character sets and dark mode support.

## Technology Stack

- **Frontend Framework**: React 19
- **Language**: TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI, shadcn/ui
- **Icons**: Lucide React

## Project Structure

```
src/
├── components/
│   ├── ui/                    # Reusable UI components
│   ├── CompletionMessage.tsx  # Completion notification
│   ├── Header.tsx             # App header with controls
│   ├── Records.tsx            # Records display
│   ├── Settings.tsx           # Settings panel
│   ├── Stats.tsx              # Statistics display
│   ├── TypingArea.tsx         # Main typing input area
│   └── TypingPractice.tsx     # Main app component
├── hooks/
│   ├── useCharacterSet.ts     # Character set management
│   ├── useCursorIdle.ts       # Cursor idle detection
│   ├── usePracticeText.ts     # Practice text generation
│   ├── useTheme.ts            # Theme management
│   └── useTypingGame.ts       # Core typing game logic
├── lib/
│   ├── charSets.ts            # Character set definitions
│   └── utils.ts               # Utility functions
├── App.tsx                    # Root component
└── main.tsx                   # Entry point
```

## Features

- **Multiple Character Sets**: Full characters, alphanumeric only, symbols only, numbers only, numbers with symbols
- **Real-time Statistics**: Typing speed and mistake counting
- **Records System**: Local storage-based record keeping
- **Dark Mode**: Toggle between light and dark themes
- **Achievements**: Clear achievements functionality
- **Responsive Design**: Works on various screen sizes

## Development

### Setup

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

### Build for Production

```bash
npm run build
```

### Lint Code

```bash
npm run lint
```

### Preview Production Build

```bash
npm run preview
```

## Key Hooks

- `useTypingGame`: Core game logic, input handling, timing, and records
- `useCharacterSet`: Character set selection and switching
- `usePracticeText`: Random text generation based on character set
- `useTheme`: Dark mode persistence
- `useCursorIdle`: Auto-hide cursor when typing

## Local Storage

The app uses browser local storage for:
- Theme preference (`isDarkMode`)
- Typing records per character set
- Achievement data

## Recent Changes

- Added numbers-only mode
- Added numbers with symbols mode
- Implemented achievement clear functionality
- Fixed ranking order for same completion times
- Expanded ranking display from 10 to 1000 records
- Fixed completion detection to require exact match
- Fixed issue where achievement screen reset completion state
