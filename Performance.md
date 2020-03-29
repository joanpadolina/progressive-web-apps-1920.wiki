## Performance

At first sight the performance looked like this. Application is not as big as others so it was not shocking to see what the results where. Performance depends solely on the device it's viewed on. It's drastically go backwards if the device has slow or no internet connection. To create a good amount of balance between serving content and not be dependent on devices there are a few things to work around this problem. We will go through a few of them to show how this project react to the modifications.

![chrome](https://github.com/joanpadolina/progressive-web-apps-1920/blob/master/readme_assets/performance/chromedev.png)

So this application had some issues with Accessebilty, Best Performance and the SEO. Let the digging begin..

__For accessebilty I've change a few things__

* Alt Tag in images

Well didn't know this but it drastically change after adding alt-tags.

* Contrast Text

Some of the colours of the text didn't have the best contrast if you're looking at the background. With the devTools in chrome the perfect amount of color was an easy fix.

![color](https://github.com/joanpadolina/progressive-web-apps-1920/blob/master/readme_assets/colorcertified.png)

+ Double Id

It's common knowledge that Id's are unique so don't forget to stay in this rule otherwise Lighthouse is going to pick this up and your application is less accessible.


__Best perfomance__

I was not sure what the error was telling me. Lighthouse mentioned something about requesting from Http instead of Http/2.
After some research HTTP2 was basically faster than the previous one which will me the app faster, I guess? So I tried this out.

What you'll need is package that handles HTTP2 and some `certifications` which are **server.key** and **server.crt**. Well I'm not a genius so googling bunch of thing what you'll do in the terminal.

Followed this tutorial by [Azat Mardan](https://webapplog.com/http2-node/).

But it did gave a lot of errors which had to be cheated out because Chrome didn't allow any suspicious link without SSL certification.

__So..__

After going back and forth with this, it ended up putting the certicates in Google Chrome which makes it "trusted" and placing this :

`/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --user-data-dir=/tmp/foo --ignore-certificate-errors --unsafely-treat-insecure-origin-as-secure=https://localhost:3000`

in the terminal which will open Google Canery and tadaá things worked.

Ran the Lighthouse once more and:
![perform2](https://github.com/joanpadolina/progressive-web-apps-1920/blob/master/readme_assets/performance/perfomance2.png)

The weird part is maybe that there was no need to touch the SEO.


The next tables are tested after creating a service worker which will show the benefits of the loading time. The size for the stylesheet has been altercated after going through the Gulp minification. Both has seemingly progress in performance.

__Performance change__

Before:
|   | localhost  | stylesheet  |  
|---|---|---|
| speed  | 1.07 s  | 62 ms  |   
| size  | 62.1 kb  | 3.8 kb  |   

![Imgur](https://i.imgur.com/WfjrIE5.png)

After:
|   | localhost  | stylesheet  |  
|---|---|---|
| speed  | 222 ms  | 14 ms  |   
| size  | 62.1 kb  | 234 B |   

![Imgur](https://i.imgur.com/cALG3Wj.png)