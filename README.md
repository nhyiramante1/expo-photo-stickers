# Photo Stickers

An Expo (React Native) app with bottom tabs: pick a photo from the device with expo-image-picker and show it in
an image viewer with reusable buttons. Built by following and extending Expo's own app tutorial.

Built for a Software Engineering course taught by Prof. Victor Norman, Calvin University, Fall 2026.
My work: the app, built step by step from the default Expo template (tabs, image viewer, buttons, image picker),
and the notes below.

![Home screen](screenshot.jpg)

**Stack:** Expo, React Native, expo-router, TypeScript.

## Run it

```sh
npm install
npx expo start        # then scan the QR code with Expo Go, or press w for the web
npx tsc --noEmit
```

## Notes

### What the default template adds over a blank one
The blank template only gives me a single App.tsx file and then leaves the remainder of the setup and configuration to me. The default template gives me expo-router's setup, i.e. file-based routing (src/app/, _layout.tsx, etc.), as well as path aliases defined in tsconfig.json that let me use @/some-file instead of relative paths like ../../ throughout the project.

### How the widgets are styled
The styles are JavaScript objects created with StyleSheet.create. They are applied via the style prop, which can be composed by passing an array where later entries override earlier ones.
For example, in button.tsx we have `style={[styles.button, { backgroundColor: '#fff' }]}`. The inline style overrides the base style from styles.button to give the primary theme its white background. There is no CSS cascade or inheritance.

### What lives in app/
app/ only holds screens and layouts. Filenames are routes. _layout.tsx wraps a directory; (tabs) groups routes without affecting the URL; +not-found.tsx catches unmatched routes.

### What lives in components/
It stores the component files that serve the screens. Components are reusable UI that can be imported into screens but aren't routes themselves. Here, Button is used twice with different props, and ImageViewer is also extracted because what it displays changes.

### What adding expo-image-picker changes
The only changes are to package.json and package-lock.json. Adding a dependency updates package.json, and package-lock.json keeps track of the exact versions of that dependency and its own dependencies so installs are reproducible.
