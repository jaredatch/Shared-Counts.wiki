### Asset Compiling
We are using gulp to compile the SASS to CSS, and minify CSS/JS. If your pull request will contain style or JavaScript changes, do the following in your dev environment:
1. Run `npm install` to install our node modules
2. Run `gulp watch` to watch the assets for changes. Any change will automatically be compiled on save.
3. If you get an error ("gulp command not found"), you'll need to install gulp-cli. Run `npm install --global gulp-cli`, then try `gulp-watch` again.