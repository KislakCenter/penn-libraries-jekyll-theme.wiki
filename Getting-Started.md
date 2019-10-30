## How we started the Penn Libraries Jekyll Theme:

1. **Identify a theme**: We found a theme that uses bootstrap that we wanted to edit: [Jekyll Clean](https://github.com/scotte/jekyll-clean). This theme includes the following files which are the properties of their
respective owners:

   * js/bootstrap.min.js - [bootstrap](http://getbootstrap.com)
   * css/bootstrap.min.css - [bootstrap](http://getbootstrap.com)
   * js/jquery.min.js - [jquery](https://jquery.com)
   * images/cc_by_88x31.png - [creative commons](https://creativecommons.org)
   * css/colorful.css - [iwootten/jekyll-syntax](https://github.com/iwootten/jekyll-syntax)

2. **Fork and name your theme**: We (Doug Emery) forked the Jekyll Clean repository, and we named this fork the Penn Libraries Jekyll Theme.

3. **Add collaborators and create branches**: Each person on the penn-libraries-jekyll-theme development team locally created branches of that fork.

   `git checkout -b **[name_of_your_new_branch]**`

4. **Create a Gemfile**: We generated a Gemfile by opening the repository in the command line and ran `touch Gemfile`. We copy and pasted Gemfile data from another file. Note that this theme requires Jekyll 3.4 or above.

```
source "https://rubygems.org"
ruby RUBY_VERSION

gem "jekyll", "3.4.3"
# to use GitHub Pages
# gem "github-pages", group: :jekyll_plugins

# If you have any plugins, put them here!
group :jekyll_plugins do
   gem "jekyll-feed"
   gem "jekyll-sitemap"
   gem "jekyll-redirect-from"
   gem "jekyll-seo-tag"
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: [:mingw, :mswin, :x64_mingw, :jruby]
```

5. **Update configuration for your new theme**: Then we went into the **_config.yml** and customized it for our theme:

```
name: Penn Libraries Jekyll Theme
description: Theme for U. Penn Libraries
baseurl: /penn-libraries
url: https://demery.github.io/penn-libraries-jekyll-theme
github: 'demery/penn-libraries-jekyll-theme'
```

Once we established a Jekyll site & tested it locally to make sure everything was working properly, we started [modifying the CSS](https://github.com/demery/penn-libraries-jekyll-theme/wiki/Modifying-Theme-CSS) to match University of Pennsylvania branding.
