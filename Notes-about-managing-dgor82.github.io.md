# Managing this site locally

## Prepare machine

1. Clone this repo

2. Create Gemfile as follows
```
echo "source 'https://rubygems.org'" >> Gemfile
echo "gem 'github-pages', group: :jekyll_plugins" >> Gemfile
```

3. Create _config.yml with basic theme:
- `echo "theme: minima" > _config.yml`

4. Install ruby
- Check if I have it with `ruby -v`, otherwise install it.

5. Install Bundler (manages Ruby gem dependencies)
- `gem install bundler`

6. Commit and push

## Edit & preview locally

- edit this repo in VS Code
- run `bundle exec jekyll serve`
- then preview in browser under `http://localhost:4000`
