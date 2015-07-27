[Jekyll](http://jekyllrb.com) is a Ruby-based framework for
automatically generating static webpages.  Jekyll is made
significantly easier to use with themes, and this site uses
the [So Simple Theme](https://github.com/mmistakes/so-simple-theme).

The big advantage of Jekyll is that it separates formatting
with content, making it much easier to maintain content.
In particular, content can be generated using the plain-text
[Markdown(http://daringfireball.net/projects/markdown/).

Running The Website Locally
===========================

The website can be served locally, substantially easing
debugging and testing.

First, clone the [repository](https://github.com/stan-dev/website_jekyll)
locally on your machine.  It should default to the `gh-pages` branch,
but be sure to double check just in case.

The following assumes that you are on Linux or OS X.  First change
into the repository,
```
> cd website_jekyll
```
then install the necessary Ruby components with
```
> sudo gem install bundler
> bundle install
```
Make sure that you don't run `bundle install` as root!

Now to run locally open up `_config.yml`, comment out the
URL pointing to GitHub, and uncomment the URL pointing to
local host.  The config should look like
```
#url: http://stan-dev.github.io/website_jekyll
url: http://localhost:4000
```