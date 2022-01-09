With a clone of the repository on your local computer it is possible to work on changes to the site and view them before updating the site online.

This is explained in [github](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll) documentation.

Once your computer has been set up, the site can be built locally by executing 

`bundle exec jekyll serve`

using a Windows command shell in the root directory of the respoitory. The output shows some warnings but seems OK:
```
C:\Users\At work\Documents\My WIP\APMP DXFG\apmp-dxfg.github.io>bundle exec jekyll serve
Configuration file: C:/Users/At work/Documents/My WIP/APMP DXFG/apmp-dxfg.github.io/_config.yml
            Source: C:/Users/At work/Documents/My WIP/APMP DXFG/apmp-dxfg.github.io
       Destination: C:/Users/At work/Documents/My WIP/APMP DXFG/apmp-dxfg.github.io/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
   GitHub Metadata: No GitHub API authentication could be found. Some fields may be missing or have incorrect data.
                    done in 2.124 seconds.
  Please add the following to your Gemfile to avoid polling for changes:
    gem 'wdm', '>= 0.1.0' if Gem.win_platform?
 Auto-regeneration: enabled for 'C:/Users/At work/Documents/My WIP/APMP DXFG/apmp-dxfg.github.io'
    Server address: http://127.0.0.1:4000/apmp-dxfg.github.io/
  Server running... press ctrl-c to stop.
```

The server address is then

`http://127.0.0.1:4000/apmp-dxfg.github.io/`

(which is not the one shown in the documentation). Paste this into your browser to view the site.

**NOTE:** A local `_site` folder will be created when rendering the site locally, but these files are not part of the repository (so don't add them!).