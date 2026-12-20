# Running and updating the portfolio site

This guide covers the current setup, how to run the site on your Mac, and how to test gem updates safely.

## Current setup (updated December 2026)

- **Ruby:** 4.0.1, installed with rbenv and pinned in `.ruby-version`
- **Bundler:** 4.1.2
- **Jekyll:** 4.4.1
- **Plugins:** jekyll-paginate 1.1.0, jekyll-sitemap 1.4.0, jekyll-toc 0.19.0
- **Sass:** sass-embedded 1.109.0 (through jekyll-sass-converter 3.1.0)
- **bigdecimal:** 4.1.4. Ruby stopped including this library automatically in 3.4, and Jekyll's template engine (Liquid 4.0.4) still needs it, so it's listed in the Gemfile.
- **Lockfile platforms:** Mac (arm64-darwin) and Linux (x86_64-linux), so both your Mac and CloudCannon can install the same gems.

**CloudCannon:** In the Site's Build Configuration, set the Ruby version to **4.0.1** yourself. Don't rely on `.ruby-version` alone, because it isn't confirmed that CloudCannon reads it. If Ruby 4.0 ever causes trouble, the fallback is 3.4.8 (change both `.ruby-version` and the CloudCannon setting).

## One-time setup on your Mac

Leave the macOS system Ruby (2.6.10) alone. rbenv installs a separate, current Ruby beside it.

1. Check that Homebrew is installed:

   ```bash
   brew --version
   ```

   If that fails, install Homebrew from https://brew.sh first.

2. Install rbenv and ruby-build:

   ```bash
   brew install rbenv ruby-build
   ```

3. Make rbenv load in every new Terminal window, then **open a new Terminal window**:

   ```bash
   echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc
   ```

4. Install Ruby 4.0.1. This takes a few minutes:

   ```bash
   rbenv install 4.0.1
   ```

5. In the site folder, confirm the version and install Bundler and the site's gems:

   ```bash
   cd ~/Documents/_dev-portfolio/project_portfolio/julesconnectsdots
   ruby -v            # should say ruby 4.0.1
   gem install bundler
   bundle install
   ```

## Running the site

```bash
cd ~/Documents/_dev-portfolio/project_portfolio/julesconnectsdots
bundle exec jekyll serve
```

Open http://localhost:4000. Press Ctrl+C in Terminal to stop the server. If you change `_config.yml`, stop and restart the server to see the change.

**Expected warnings:** The build prints "DEPRECATION WARNING [import]: Sass @import rules are deprecated". These are only warnings: the site builds fine. They become errors in a future Sass 3.0, so the stylesheets in `css/` and `_sass/` should eventually move from `@import` to `@use`.

## Testing a gem update

Always do updates on a separate branch, never directly on `main`.

1. Make a branch and save a copy of the working lockfile:

   ```bash
   git switch -c gem-update
   cp Gemfile.lock Gemfile.lock.backup
   ```

2. Update everything, or one gem at a time:

   ```bash
   bundle update
   # or
   bundle update jekyll-sitemap
   ```

3. Run the site with `bundle exec jekyll serve` and check http://localhost:4000:

   - [ ] Site builds without errors in Terminal
   - [ ] Homepage loads correctly
   - [ ] About page renders
   - [ ] Blog page and its pagination work
   - [ ] All four case studies in Projects look right
   - [ ] Navigation, styles and images work
   - [ ] /draft/ pages return "not found" (drafts are private)

4. **If everything works:** delete the backup, commit `Gemfile.lock`, and push the branch so CloudCannon can build it.

   ```bash
   rm Gemfile.lock.backup
   git add Gemfile.lock
   git commit -m "Update Ruby gems"
   ```

5. **If something breaks:** stop the server (Ctrl+C), restore the backup, and reinstall:

   ```bash
   mv Gemfile.lock.backup Gemfile.lock
   bundle install
   bundle exec jekyll serve
   ```

## Notes

- Never run `gem update --system` or `sudo gem install`. Those change the macOS system Ruby.
- `Gemfile.lock` is what keeps updates from breaking the site. Commit it whenever it changes.
- Only update gems when you have a reason (security, new features, CloudCannon changes).
- `_config.yml` sets the drafts collection to `output: false`, so files in `_drafts/` stay in the repo and CloudCannon but aren't published.
