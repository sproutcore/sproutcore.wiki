## Hashed build (default)
After having run ```sproutcore build``` you will find a folder in your project called build.
The contents of this folder is something like:

```
build/
  static/
    sproutcore/
      animation/
      bootstrap/
      ...
    todos/
      en/
        7d4f2f0a289b625864d5a2f18bfb554fb28287ea/
          index.html
          javascript.js
      es/
        7d4f2f0a289b625864d5a2f18bfb554fb28287ea/
          index.html
          javascript.js
```

sproutcore holds SproutCore's frameworks while the rest are your apps.
 
The en and es folders carry English and Spanish-localized versions of your app, respectively. Of course you can add additional localizations.
 
That nasty hex string (7d4f2f0a289b625864d5a2f18bfb554fb28287ea) is your application's build number.
 
Build numbers are hashes of your application's content. When you modify your app in any way and re-run sc-build, it will automatically generate and assign it a new build number.

### What to copy and where to copy it

SproutCore hard-codes resource paths, so things have to be in a certain location in your web server's document directory. Assuming your web server's document root is /var/www, you should copy your entire local static directory into it, so it looks like this

```
var/
  www/
    static/
      sproutcore/
        animation/
        bootstrap/
        ...
      todos/
        en/
          7d4f2f0a289b625864d5a2f18bfb554fb28287ea/
            index.html
            javascript.js
```

Now things are in the right place for the web client to find them and you can access your application at http://example.com/static/todos/en/7d4f2f0a289b625864d5a2f18bfb554fb28287ea/index.html.
 
However that url is rather ugly (intentionally so for versioning purposes). Fortunately your can symlink your app's index.html anywhere you like since it hardcodes its paths. For instance, if we wanted our todos application available at http://example.com/todos we could have the following web document root directory structure:

```
var/
  www/
    todos -> static/todos/en/7d4f2f0a289b625864d5a2f18bfb554fb28287ea
    static/
      sproutcore/
        animation/
        bootstrap/
        ...
      todos/
        en/
          7d4f2f0a289b625864d5a2f18bfb554fb28287ea/
            index.html
            javascript.js
``` 
Here /var/www/todos is a symlink to /var/www/static/todos/en/7d4f2f0a289b625864d5a2f18bfb554fb28287ea/index.html.
 
When time comes to redeploy, you'll want to write a script that somehow copies (rsync, scp, git) your local tmp/build/static folder to your web server's /var/www/static directory and updates your symlinks to point at their newer build numbers.
