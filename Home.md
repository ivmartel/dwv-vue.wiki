Welcome to the dwv-vue wiki!

For now the wiki is used to store unordered notes...

## Build
The project is set to build to the trunk folder on the gh-pages branch.

Prepare:
1. checkout the `master` branch
1. in `package.json`, update the version number
1. in `vue.config.js`, change `demo/trunk` to `demo/stable` (see [config/#publicpath](https://cli.vuejs.org/config/#publicpath))
1. commit and push (`master` branch)

Create build and publish:
1. run `yarn run build` in the root folder, the build is in the `dist folder`, copy it out of the sourced control folder
1. checkout the `gh-pages` branch
1. copy the content of the build folder to the `demo/stable` folder
1. commit and push (`gh-pages` branch)
1. test the live stable demo
1. create a github release with a tag equal to the version and the zipped build folder as asset

Post steps:
1. checkout the `master` branch
1. in `package.json`, update the version number
1. in `vue.config.js`, change `demo/stable` to `demo/trunk`
1. commit and push (`master` branch)