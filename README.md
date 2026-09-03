# sample-mobile-app-template

My reusable Expo + React Native + TypeScript starter. Clone it as the base for a
new app instead of setting up navigation, linting, and CI from scratch every
time.

## Why this exists

Every new app needs the same thing: a stack navigator and a place to hang
screens off it. This repo is that skeleton, already wired up. Instead of
re-installing React Navigation and re-figuring the `NavigationContainer` /
`Stack.Navigator` / `RootStackParamList` boilerplate each time, clone this and
start adding screens.

The pattern to follow:

- **One navigator file** — `src/navigator/StackNavigator.tsx` holds the container,
  the stack, and `RootStackParamList` (the typed list of every screen + its
  params). This is the single source of truth for what screens exist.
- **One file per screen** in `src/screens/`, each a plain `React.FC`.
- To maintain screens you touch two places: add the screen to
  `RootStackParamList`, and add a `<Stack.Screen>` for it. Nothing else.

## Stack

- Expo SDK 54, React Native 0.81, React 19
- TypeScript
- React Navigation (native-stack)
- ESLint (`eslint-config-expo`)
- GitHub Actions CI (lint + typecheck)

## Use this template

```bash
# clone into a new project folder
git clone https://github.com/<you>/sample-mobile-app-template.git my-app
cd my-app
rm -rf .git && git init          # start fresh history

npm install
npm start                        # then press i / a / w
```

Then rename the app in `package.json` (`name`) and `app.json` (`name`, `slug`).

## Scripts

| Command             | What it does                        |
| ------------------- | ----------------------------------- |
| `npm start`         | Start the Expo dev server           |
| `npm run android`   | Start on Android                    |
| `npm run ios`       | Start on iOS                        |
| `npm run web`       | Start on web                        |
| `npm run lint`      | ESLint over the repo                |
| `npm run typecheck` | `tsc --noEmit`                      |

## Structure

```
App.tsx                          # renders <StackNavigator />
src/
  navigator/StackNavigator.tsx   # NavigationContainer + stack + RootStackParamList
  screens/SampleScreen.tsx       # example screen
  assets/                        # icons / splash (referenced from app.json)
.github/workflows/ci.yml         # runs lint + typecheck on push / PR
```

## Add a screen

1. Create `src/screens/MyScreen.tsx` exporting a `React.FC`.
2. Add it to `RootStackParamList` in `src/navigator/StackNavigator.tsx`
   (`MyScreen: undefined;`, or `MyScreen: { id: string };` if it takes params).
3. Add `<Stack.Screen name="MyScreen" component={MyScreen} />` to the navigator.

Navigate with `navigation.navigate("MyScreen")`.

Building this setup by hand in another project instead of cloning? See
[DevNotes.md](./DevNotes.md) for the step-by-step.

## CI

`.github/workflows/ci.yml` runs `npm run lint` and `npm run typecheck` on every
push to `main` / `master` and on every pull request. Keep both green.

## Notes

- After installing new native deps, restart the bundler with `npx expo start -c`.
- Environment variables: copy `.env.example` to `.env`.
