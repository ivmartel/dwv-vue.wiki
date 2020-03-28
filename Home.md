Welcome to the dwv-vue wiki!

For now the wiki is used to store unordered notes...

## Build
The project is set to build to the trunk folder on the gh-pages branch.

For a stable build:
- in `package.json`, update the version number
- in `vue.config.js`, change `demo/trunk` to `demo/stable`
- commit and push the changes
- create a github release with a tag equal to the version
- run `yarn run build` in the root folder, the build is in the `build folder`
- commit and push the build to the gh-pages branch under `demo/stable` 