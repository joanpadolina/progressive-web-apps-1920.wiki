## Performance

Performance depends solely on the device it's viewed on. It's drastically go backwards if the device has slow or no internet connection. To create a good amount of balance between serving content and not be dependent on devices there are a few things to work around this problem. We will go through a few of them to show how this project react and as we go.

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