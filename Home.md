# Welcome

Framework V2 is a rewrite of the current Framework (combining the home suite and common template code) to create a cleaner, more robust, and easier framework to manage within the Cascade instance at UMKC.

## Workflow

1. Locally: Pull the latest code from origin/main (production) or origin/development (pre-production)
  1. Branch from either of these bases and write your code
  2. Create a pull request to merge into development
  3. Code will be reviewed and merged into development
  4. Pull Requests will be managed and pulled into the main environment on a scheduled upgrade days
2. Remote: Named origin. This repository will feature:
  1. Main - Production level code
  2. Development - GitHub.io pre-production environment
  3. Others - Feature and hotfix branches. Pushed and merged via pull request

## Dependencies

- Git for source control; remote hosted on GitHub
- Node.js - Package ecosystem, required for:
  - [ViteJS](https://vitejs.dev) - For frontend tooling

## Contributing

Contributions to this repository should be made using the [Github Flow](https://github.com/XavierUniversity/V4/wiki/Workflow) branching model, where reasonable and should, at a minimum, follow these standards.

1. Main should be clean and production ready.
2. Commit often.
3. Feature branches get pushed to the remote and merged via Pull Request
4. Main is pushed up to production as soon as features are ready.

## Deployment

There are a number of commands for use within the front end tools; of note, there is one for development, and one for deployment.

* `npm run dev` - used for handling all development work. HTML, SCSS and JS will be compiled and/or minified on the local environment and access within a localhost window. While developing, this can be running within the CLI
* `npm run build` - used for building production level assets. Images, JS and CSS will all be compiled and ready for depolyment within Cascade.
  * **Note:** There is at least one file asset in the footer that will need to be remapped when uploaded to Cascade to ensure the file renders properly. This is for the `footer__top` area. Anytime CSS is placed in Cascade, this file needs to be remapped.

## Getting Started

To install ViteJS, follow the instructions at vitejs.dev/guide. Then clone this repository and run `npm install && npm run dev`.
