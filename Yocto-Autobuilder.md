Some notes on setting up Autobuilder.

If you're done builds before you'll have a download directory. Save some time and point to it to save fetching.

config/autobuilder.conf
has pretty much all the default settings for paths etc.
you'll note there is /tmp/yocto-autobuilder
symlink it to somewhere you would prefer and you can avoid modifying all the other settings pointing to that directory, including you're download directory.