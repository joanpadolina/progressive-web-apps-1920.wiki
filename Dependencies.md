
## Table of Contents
1. [Nodejs](#nodejs)
1. [Express](#express)
1. [EJS](#ejs)
1. [Manifest](#manifest)
1. [Service Worker](#service-worker)
1. [Heroku](#heroku)

This application is manufactured to run server-sided. The reason for this is to create a more depended and easy to use application without losing data. Because applications are being viewed on different devices the performance can slower than usual.

The basics for creating a server sided applications are

* ## NodeJs

>As an asynchronous event-driven JavaScript runtime, Node.js is designed to build scalable network applications. In the following "hello world" example, many connections can be handled concurrently. Upon each connection, the callback is fired, but if there is no work to be done, Node.js will sleep. - [Nodejs](https://nodejs.org/en/about/)

* ## Express

This is the way of routing through the pages. Express requires a **request and response**. 

```js
app.get('/', (req, res) => res.send('Hello server'))
```
In this example the __'/'__ means the root or the first page and the __response__ would send __'Hello world'__.

* ## EJS 
A templating tool to create dynamic pages which sends and renders different data. So for this it's easy to not repeat yourself by creating the same page over and over again. 
EJS stands for __Embedded Javascript__ it uses inline coding for javascript so the syntax are different than the normal HTML. 
The main thing used in this project are two things:

`<%= data.name %> `  // for data output.

`<%- include('path/file.ejs')` //  include partial file like head or footer which can be __re-use__ on each page

> Read full documentation at -  [EJS](https://ejs.co/#docs)

* ## Manifest

### What's a Manifest?
Good question! Let's read what MDN has to say about this new subject.

> Web app manifests are part of a collection of web technologies called progressive web apps (PWAs), which are websites that can be installed to a device’s homescreen without an app store. Unlike regular web apps with simple homescreen links or bookmarks, PWAs can be downloaded in advance and can work offline, as well as use regular Web APIs. - MDN

Well that's pretty clean explanation how manifest work. So this project is downloadable for offline viewing? Yes basically, the application can be download to your desktop. To test this you need to download [Google canary](https://www.google.com/chrome/canary/). After downloading the application can now be access by searching it, if using MacOS press `cmd+spacebar` and search the application.
And Voilà..
![download app](https://i.imgur.com/4G7or7E.png)

The manifest is basically a JSON file where you tell the name of the application and/or which icon you are gonna use.

```json
{
    "name": "New York News API",
    "short_name": "News",
    "description": "fetching the latest news around the world",
    "start_url": "/",
    "background_color": "#fff",
    "display": "standalone",
    "scope": "/",
    "theme_color": "#000",
    "icons": [{
        "src":"img/newsicon.png",
        "type":"image/png",
        "sizes":"512x512"
    },{
        "src": "img/newsicon_65x65.png",
        "type": "image/png",
        "sizes": "65x65"
    }]

}
```

* ## Service worker

What happens if there is no internet or relatively slow internet, what happens to your application?
Well it probably won't load or there is no acces to the data. With a service worker javascript file it will create the solution for you.  
It is a communication tool to your pages but it won't acces the direct document object model(DOM). This way you can control the response of the application even with slow internet. Caching is therefor an important thing with service workers and they are promise based.

![Imgur](https://i.imgur.com/Ju8LoJD.png)

To be able to use a Service Worker, try adding the next code underneath the body just before the `</body>` end tag. Here the registration would be succesfull when 

```js
    if ('serviceWorker' in navigator) {
        window.addEventListener('load', function () {
            navigator.serviceWorker.register('/sw.js').then(function (registration) {
                // Registration was successful
                console.log('ServiceWorker registration successful with scope: ', registration.scope);
            }, function (err) {
                // registration failed :(
                console.log('ServiceWorker registration failed: ', err);
            });
        });
    }
```

__serviceworker.js__

The core steps of the SW are:

1. Installation - waitUntil
1. Activation
1. Fetching - respondWith


*self is the same a 'this'*

```js
self.addEventListener('install', (e) => {
    console.log('installing ', e)
    e.waitUntil()

})

self.addEventListener('active', (e) => {
    console.log('activating ', e)
})

self.addEventListener('fetch', (e) => {
    console.log('fetching ', e)
    e.respondWith()
})
```


*Both Service worker and Manifest needs to be served from the `dist folder or public`, otherwise it won't work.


* ## Heroku

Deploy time.

If working on a serversided web-app there are some things that isn't obvious. In many cases you'll have what the call a static html file which include an `index.html`. This would by default shows in Github pages. But in this case we are working with a templating tool that generates dynamic data into a page, EJS. It won't show the application build and you'll be needing a Deploy mechanism to make this work. Deploy it where you use a `cloud` to manage your build server. Therefor the easy path would using [Heroku](https://dashboard.heroku.com/login).

### *What do you need?

For Heroku there is a lot of important you should be looking at. But the obvious ones is listed below.

1. __Port__ 
If you hardcoded your port like this: 
```js
const port = 3000
``` 
there's a good chance it won't work on heroku. Instead create an `.env` file where you store important data like API keys or accounts. And pass this your port like: 
```js  
const port = process.env.PORT

```
2. __Build__
In your package.JSON check which command is starting up the server. This can be `npm run start` which passes the code:
```json
"scripts": {
 "start": "node server.js"
}
```

3. __Check Heroku Logs__
![heroku logs](https://i.imgur.com/x6u2xlc.png)

This is a little basic but read what the error has to say. Google this error and maybe you'll get wiser and knows how to deal with it the next time you deploy an application. I've noticed that these errors are sometimes to complex where you actually don't know where to begin. Ask someone who has more experience because they probably faced the same problem as you.



## Source
[Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest)