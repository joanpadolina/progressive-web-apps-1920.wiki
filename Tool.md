# Introduction

In this subject a lot of new things came across about tooling. At first it was hard to understand what the hell "tooling" was. The way it was explained was a little broad and got tangled in other code. The way tooling is used in this project are by using NPM packages.



## Table of contents

1. [Package json](#packagejson)
1. [Gulp](#gulpfilejs)

## Package.JSON

To be able to build for example a stylesheets Gulp was one of the tooling used. They way gulp work is creating by first making a `gulpfile` and bind keywords to it. This is called a script and is used in the terminal by typing in `npm run ... `

At first try the script looked like this. 
```json
  "scripts": {
    "prestart:dev": "npm run start",
    "poststart": "npm run watch",
    "start": "node server.js",
    "start:dev": "nodemon server.js -e html,js,css",
    "build:css": "node gulp",
    "build:js": "node build_script/build-js.js",
    "watch": "chokidar 'src/css/*.css' --command 'npm run build:css' & chokidar 'src/js/*.js' --command 'npm run build:js' ",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
```
A lot of experiments and building just for the CSS or the Javascript. Nodemon is watching for changes, same for the chokidar. But after getting a good glance this looked a lot. But mostly unnecessary. A problem did come across  after doing it this way. How could this be used simultaneously? Editing the stylesheet whilst the server was up and running.

A good sempai (Mikael) suggested using `concurrently`. Reading into it the old setup was "to much" and a [gulpfile](#gulpfilejs) was missing in this project.

After reconstructing the old setup, the script and code are a lot shorter and easy to read and looked like this.
```json
  "scripts": {
    "dev": "concurrently \"nodemon ./server.js\" \"gulp watch\"",
    "start": "node server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
# But WHY?

Why is it necessary to do all this work just te clean up de CSS? Which would also put the css code in one rule.
Often, mainly on big/organised project, there's more than one stylesheet and javascript functionalities. So this would be a lot of code to read which would eventually get slower overtime because it will handle a lot of request. What you want is to `Minify or Simplify` the codes you've worked hard on. So instead of manually doing this, which can be time consuming like in the first scripts mentioned above, you can automatically set this up with gulp and concurrently.

## Gulpfile.JS

```js
const gulp = require('gulp');
const concat = require('gulp-concat'),
	cssMini = require('gulp-clean-css')

gulp.task('build', function () {
	console.log('Hello Gulp!')
	return gulp.src([
			'./src/css/styles.css'
		])
		.pipe(concat('styles-concat.css'))
		.pipe(cssMini())
		.pipe(gulp.dest('./public/css'))
})
gulp.task('watch', function () {
	gulp.watch('./src/css/*.css', gulp.series('build'))
})

```

Npm installs
