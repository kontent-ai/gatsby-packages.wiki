_This page is primarily for the maintainers of this repository._

To publish the new version of gatsby-source-kentico-cloud npm package follow these steps:
1. Increase version in [package.json](https://github.com/Kentico/gatsby-source-kentico-cloud/blob/master/package.json#L4)
    * Follow the [Semantic versioning system](https://semver.org).
    * See [travis guide](https://docs.travis-ci.com/user/deployment/npm/) for further npm deployment configuration
2. Create a pull request with the change
    * If you need to add new files to the npm bundle - list them in [.npmignore](https://github.com/Kentico/gatsby-source-kentico-cloud/blob/master/.npmignore) file (with `!` prefix) and also to the [.gitignore](https://github.com/Kentico/gatsby-source-kentico-cloud/blob/master/.gitignore)
3. After the pull request is merged to the `master` branch, [Create a new release](https://github.com/Kentico/gatsby-source-kentico-cloud/releases/new)
    * **Use tag syntax as is recommended**
    * **Use same version as it is in `package.json` file**
4. _After the successful release a new Travis build is performed and since the last commit is tagged - new version is published automatically_

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/gatsby-source-kentico-cloud/wiki/How-to-publish-new-version-of-the-source-plugin?pixel)
