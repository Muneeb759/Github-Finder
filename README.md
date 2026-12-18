# GitHub Finder

Search GitHub users by name and open their profiles, built with React and Vite on top of the GitHub REST API.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Ant Design](https://img.shields.io/badge/Ant_Design-0170FE?style=flat-square&logo=antdesign&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-7F5AF0?style=flat-square)

**Live demo:** https://muneeb759.github.io/Github-Finder/

## Features

- Search users by name through the GitHub API
- Profile page with user details
- Global state with React Context and reducers (`GithubState`, `AlertState`)
- Alerts, loading spinner, About and 404 pages

## Project structure

```
src/
  App.jsx
  Components/
    Layout/   (Navbar, Alert, Spinner)
    Pages/    (Home, About, NotFound)
    users/    (Search, Users, UserItem, User)
  Context/
    Github/   (context, reducer, state)
    Alert/    (context, reducer, state)
```

## Run locally

```bash
git clone https://github.com/Muneeb759/Github-Finder.git
cd Github-Finder
npm install
npm run dev
```

Vite prints the local URL (usually http://localhost:5173).

## Author

**Muhammad Muneeb** · [Portfolio](https://m-muneeb.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/muhammad-muneeb19/) · [GitHub](https://github.com/Muneeb759)

## License

Released under the [MIT License](LICENSE).
