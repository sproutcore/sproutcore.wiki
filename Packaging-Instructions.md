	 	
# Mac OS X installer
To create the installer, you need to have a few things installed first.

* Universal Binary of Ruby [https://github.com/wagenet/packager/wiki/Ruby-Universal-Binary-Installation]	 	

* packager gem (gem install packager)

Once those dependencies are met, you can generate a new build of Sproutcore using rake.	 	

Inside the Abbot repo run the following...

```
$ vi VERSION.yml            // Update to new version
$ rake release:prepare      // Updates the changelog and sproutcore framework
$ rake release:deploy       // Generates gemfiles, and optionally Pushes to Ruby Gems
$ rake pkg                  // Generates Install Package
```

### Additional notes:
In the .dmg image, there is a hidden folder called .background, in it is a PSD file and PNG file for the background used in the DMG.
