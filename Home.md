Welcome to the fraktur-simplified wiki!

Self-hosted Jekyll site adapted to work on github pages with pages at roozemond.github.io/fraktur-simplified

Added to _config.yml: baseurl: /fraktur-simplified

Then: replace {{ site.url }} by {{ site.url }}{{ site.baseurl }} in files in _includes folder

Also: in head files replace href="/" by href="{{ site.url }}{{ site.baseurl }}"

To test locally set baseurl='' e.g. bundle exec jekyll serve --baseurl ''   (site is at localhost:4000)
