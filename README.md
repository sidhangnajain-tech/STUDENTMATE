# Academic Organizer — recovered code

This archive was reconstructed from the uploaded `Document1(1).docx`. It contains the Webpack bundle and 29 extracted application modules under `recovered-source/`.

## Important limitations

- The recovered modules are **Webpack-transformed development output**, not the original clean React source files. Imports are represented as `__webpack_require__` calls and JSX has been compiled.
- `bundle.js` is the full captured Webpack development bundle. It includes React and other bundled dependencies, plus development/HMR client code. It may rely on the original preview server and is **not guaranteed to run by opening it locally**.
- The document did not provide a verified `package.json`, original build configuration, backend source, API server, database schema, or environment variables. Those have not been invented or represented as recovered.
- This is a recovery/inspection archive, not yet a clean, independently installable project.

## Open in VS Code

1. Extract this ZIP.
2. Open the extracted `academic-organizer-recovered` folder in VS Code.
3. Browse `recovered-source/` for the app modules, or inspect `bundle.js` for the complete captured bundle.
4. Start with `recovered-source/App.js`, `recovered-source/pages/`, `recovered-source/context/`, and `recovered-source/lib/`.

## Recovered application modules

- `App.js`
- `components/AttendanceRing.jsx`
- `components/Layout.jsx`
- `components/ui/avatar.jsx`
- `components/ui/badge.jsx`
- `components/ui/button.jsx`
- `components/ui/card.jsx`
- `components/ui/checkbox.jsx`
- `components/ui/dialog.jsx`
- `components/ui/input.jsx`
- `components/ui/label.jsx`
- `components/ui/progress.jsx`
- `components/ui/select.jsx`
- `components/ui/sonner.jsx`
- `components/ui/tabs.jsx`
- `context/DataContext.jsx`
- `context/ThemeContext.jsx`
- `index.js`
- `lib/attendance.js`
- `lib/sampleData.js`
- `lib/utils.js`
- `pages/About.jsx`
- `pages/Assignments.jsx`
- `pages/Attendance.jsx`
- `pages/Dashboard.jsx`
- `pages/Planner.jsx`
- `pages/Subjects.jsx`
- `App.css`
- `index.css`
