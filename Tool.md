# Table of contents

1. [NPM]()
1. [Gulp]()

## Package.JSON
```json
  "scripts": {
    "dev": "concurrently \"nodemon ./server.js\" \"gulp watch\"",
    "start": "node server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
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
