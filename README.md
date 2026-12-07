<div align="center">

<img src="public/logopng.png" alt="Todo list logo" height="112">

# Todo list for teams

**Make a list. Share a code. Get it done together.**

![Next.js 9.4](https://img.shields.io/badge/Next.js-9.4-407bff?style=for-the-badge&labelColor=263238&logo=nextdotjs&logoColor=white)
![React 16.13](https://img.shields.io/badge/React-16.13-407bff?style=for-the-badge&labelColor=263238&logo=react&logoColor=white)
![Material-UI 4](https://img.shields.io/badge/Material--UI-4-407bff?style=for-the-badge&labelColor=263238&logo=mui&logoColor=white)
![Firebase 7](https://img.shields.io/badge/Firebase-7-407bff?style=for-the-badge&labelColor=263238&logo=firebase&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-407bff?style=for-the-badge&labelColor=263238)

<img src="public/onboarding.svg" alt="Two teammates giving each other a high five" width="360">

</div>

A task list with accounts and teams. When someone assigns you a task, it appears on your screen without a refresh.

```mermaid
sequenceDiagram
    actor A as Asha
    participant F as Firebase
    actor B as Ben
    A->>F: Sign up and create a team
    F-->>A: Team code
    A->>B: Here's the code
    B->>F: Sign up and join with the code
    A->>F: Assign "Book the venue" to Ben
    F-->>B: The task appears
    B->>F: Mark it completed
```

| On your own | With a team |
| --- | --- |
| Sign up and log in | Create a team and get its code |
| Create, edit and delete tasks | Join a team with a code |
| Mark tasks as completed | See who is in your team |
| | Assign tasks and see them in real time |

## Try it

**[todo.shez.app](https://todo.shez.app)** runs the simpler version, [todo-app-nextjs](https://github.com/mohamedshez/todo-app-nextjs), which has no accounts or teams. To use the team features, run this one yourself:

```bash
git clone https://github.com/mohamedshez/nextjs-todo-list.git
cd nextjs-todo-list
npm install
npm run dev
```

Open <http://localhost:3000>. This project uses Next.js 9, so you may need an older Node release.

### Use your own Firebase project

1. Create a project in the [Firebase console](https://console.firebase.google.com/), with Authentication and Firestore switched on.
2. Put its web settings in [`next.config.js`](next.config.js).
3. Write Firestore rules for your users. The ones in [`firestore.rules`](firestore.rules) block all reading and writing, so the app can't load or save tasks with them.

> [!NOTE]
> Every push to `main` deploys to Firebase Hosting, and every pull request gets a preview there. The settings are in [`.github/workflows`](.github/workflows).

## Find your way around

| Folder | What's inside |
| --- | --- |
| [`pages`](pages) | Home and login |
| [`containers`](containers) | The home, task and team screens |
| [`components`](components) | Task lists, team lists and dialogs |
| [`contexts`](contexts) and [`hoc`](hoc) | Sharing the signed-in user and Firebase with the screens |
| [`lib`](lib) | Firebase, sessions and redirects |

Built for a front-end tech test. [Read the brief](TechTest.md).

## Credit and licence

Based on [nextjs-todo-list](https://github.com/jrgarciadev/nextjs-todo-list) by Junior García, copyright © 2020, under the [MIT licence](https://github.com/jrgarciadev/nextjs-todo-list/blob/master/license.md). This version changes the layout, the home and login pages, and the Firebase setup. It is also under the [MIT licence](LICENSE.md).
