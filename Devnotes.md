# Release new version

## Composer
Create a release via Github interface

## Standalone Zipfile
Make sure you have an updated clone of the repository in a folder named justimmo-wordpress-plugin.
Replace x.x.x in tar command with version number and upload the file to the previously created release via Github Interface
```bash
git checkout package
git rebase origin/master
composer update --with-dependencies
git push --force origin package
cd ..
tar -czv --exclude=.idea --exclude=.git --exclude=.svn --exclude=.git -f justimmo-wordpress-plugin-x.x.x.tar.gz justimmo-wordpress-plugin
zip --exclude="*.idea*" --exclude="*.git*" --exclude="*.svn*" -r justimmo-wordpress-plugin-x.x.x.zip justimmo-wordpress-plugin
```

## Wordpress Plugin Archive
tbd as soon as we get svn access


