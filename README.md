# Taskify

A drag-and-drop to-do app built with React and TypeScript.

**[Open the live demo](https://manishchaudhari-11.github.io/Taskify-React/)**

![Taskify with three active tasks and one completed task](docs/screenshot.png)

## What it does

- Add, edit and delete tasks.
- Drag tasks between the Active and Completed columns, or up and down to reorder them.
- Click the tick to cross a task out without moving it. Click it again to undo.
- Use it on a phone: the columns stack on narrow screens.

Tasks live in memory only, so refreshing the page clears them.

## Built with

- React 18 and TypeScript, set up with Create React App
- [react-beautiful-dnd](https://github.com/atlassian/react-beautiful-dnd) for drag and drop
- react-icons for the icons, and plain CSS on top of Bootstrap's base styles
- GitHub Actions and GitHub Pages for hosting

## Run it locally

You need Node.js (the deployment uses version 22).

```bash
git clone https://github.com/ManishChaudhari-11/Taskify-React.git
cd Taskify-React
npm ci
npm start
```

The app opens at <http://localhost:3000>. `npm run build` writes a production build to `build/`.

## How the code is organised

| File | Role |
| --- | --- |
| `src/App.tsx` | Holds the two task lists and handles what happens when a drag ends |
| `src/components/InputField.tsx` | The form for adding a task |
| `src/components/TodoList.tsx` | The two columns, each a drop area |
| `src/components/SingleTodo.tsx` | One draggable task, with edit, delete and done |
| `src/components/model.tsx` | The `Todo` type |

## Deployment

Every push to `master` builds the app and publishes it to GitHub Pages through [`deploy.yml`](.github/workflows/deploy.yml). Pull requests are built but not published.
