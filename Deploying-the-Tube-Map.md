## Frontend
If you want to deploy changes you've made to the frontend, you need to update the "gh-pages" branch of the repository. The frontend is hosted via Github pages and the changes are live. 

* Switch to the `sequenceTubeMap/frontend/` folder
* Create a local configuration setting BACKEND_URL to the Azure server:
`echo '{"BACKEND_URL": "http://api.wbeyer.com"}' > config.json`
* Run `node_modules/gulp/bin/gulp.js` to build the frontend into the `sequenceTubeMap/frontend/dist` directory
* Create a new directory outside of the `sequenceTubeMap` directory. For example, you can name the directory `newfrontend`
* Switch to the `sequenceTubeMap/frontend/dist` folder
* Copy all the new frontend files from there into the `newfrontend` directory: `cp -r* ../../../newfrontend` so that you don't lose all your new files when checking out the gh-pages branch
* Checkout the gh-pages branch of the previous frontend files: `git checkout origin/gh-pages`
* Create a new gh-pages branch for the new frontend files: `git checkout -b gh-pages`
* Copy the new frontend files back into current directory: `cp -r ../newfrontend/* .`
* Add and commit the new frontend files using `git commit -a`
* Push the changes to your gh-pages branch
