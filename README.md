# Bootstrap 4, Font Awesome 4, Webpack 4 Starter

> [!WARNING]
> **This project is archived and no longer maintained.**
>
> It was built in the webpack 4 era, when wiring Bootstrap, Font Awesome, Sass and HMR together took real effort. Every part of it has since been superseded: Bootstrap 4 reached end of life in January 2023, Font Awesome 4 and `font-awesome-loader` are abandoned, and `node-sass` doesn't build on Node versions newer than 14.
>
> These days [Vite](https://vite.dev) does all of this with almost no config:
>
> ```
> npm create vite@latest my-site -- --template vanilla
> cd my-site
> npm i bootstrap @popperjs/core @fortawesome/fontawesome-free sass
> ```
>
> Then, in `main.js`:
>
> ```js
> import 'bootstrap/scss/bootstrap.scss';
> import 'bootstrap';
> import '@fortawesome/fontawesome-free/css/all.css';
> ```
>
> The original README is kept below for reference.

---

Created to make your life super easy.

Using battle-tested solutions. Features:
- Working Bootstrap JS and CSS inclusion
- Working Font Awesome icons
- Working Hot Module Reloading
- Prettier to automatically format JavaScript
- Eslint to maintain JavaScript code quality
- Autoprefixer for browser support
- Scripts for running dev server / building prod

## Instructions

```
git clone git@github.com:Kuzirashi/bootstrap-font-awesome-webpack-starter.git

cd bootstrap-font-awesome-webpack-starter

yarn
yarn dev
```

## Author

Created by Daniel Kmak.

<a href="https://stackoverflow.com/users/2166409/daniel-kmak">
  <img src="https://stackoverflow.com/users/flair/2166409.png" width="208" height="58" alt="profile for Daniel Kmak at Stack Overflow, Q&amp;A for professional and enthusiast programmers"
    title="profile for Daniel Kmak at Stack Overflow, Q&amp;A for professional and enthusiast programmers">
</a>

## License

MIT.