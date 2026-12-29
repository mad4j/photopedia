[![Build Status](https://travis-ci.org/mad4j/photopedia.svg?branch=master)](https://travis-ci.org/mad4j/photopedia)

# photopedia
are you able to guess the photographer behind each photo?

Please visit https://mad4j.github.io/photopedia/

The site is published by GitHub Pages from the `master` branch (Settings → Pages → Deploy from a branch → `master` / `(root)`). Don't publish from a feature branch: deleting it takes the site offline.

## Install Jekyll on Ubuntu

Get your system updated:

`$ sudo apt-get update`

Install Ruby and need developement environment:

`$ sudo apt-get install ruby ruby-dev make gcc`

Install needed stuff:

`$ sudo gem install jekyll bundler`


## Create a new Jekyll site

Setup local site:

`$ jekyll new <folder-name>`

Add these lines to GemFile:

```
source 'https://rubygems.org'
gem 'github-pages', group: :jekyll_plugins
```
Install needed stuff:

`$ bundle intall`
