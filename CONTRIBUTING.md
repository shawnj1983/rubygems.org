# Contribution Guidelines

Want to get started working on RubyGems.org? Start here!

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## Where to start

If you're looking for something to work on, check the [good first issue](https://github.com/rubygems/rubygems.org/labels/good%20first%20issue) label on GitHub Issues. Reviewing and testing [open Dependabot PRs](https://github.com/rubygems/rubygems.org/pulls/app%2Fdependabot) is another great way to get familiar with the codebase.

Once your PR is open, the core team typically reviews within a week. If you haven't heard back after two weeks, feel free to ping the thread.

## Development Setup

RubyGems.org is a Ruby on Rails 8 application backed by PostgreSQL, OpenSearch, and Memcached. The quickest way to get everything running is with Docker Compose, which manages all three services for you.

> [!NOTE]
> If you need to host your own gem server rather than contribute to rubygems.org itself, check out [Gemstash](https://github.com/bundler/gemstash) instead.

### Quick start

**1. Start the database and search services**

```bash
docker compose up -d
```

This starts PostgreSQL 14, Memcached, and OpenSearch. The `-d` flag runs them in the background.

**2. Install Ruby**

The required version is in `.ruby-version` (currently `4.0.2`). Use your preferred version manager: [rbenv](https://github.com/rbenv/rbenv), [mise](https://mise.jdx.dev), and [asdf](https://asdf-vm.com) all work well.

**3. Install dependencies and start the server**

```bash
./bin/setup
```

This installs gems, copies `config/database.yml` from the sample, prepares and seeds the database, installs the Playwright browser used by system tests, and starts the Rails server. Pass `--skip-server` if you only want to run the setup steps.

Visit [http://localhost:3000](http://localhost:3000) in your browser. That’s it!

### GitHub Codespaces

You can open this repository in [GitHub Codespaces](https://github.com/codespaces) for a zero-install cloud environment.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/rubygems/rubygems.org?quickstart=1)

### Running tests

System tests run in Chromium via Playwright. `bin/setup` installs the browser for you; if you ever need to install it directly:

```bash
bin/playwright install chromium
```

With the services from step 1 running:

```bash
bin/rails test:all
```

### Formatting and linting

We use RuboCop for Ruby and Prettier for JavaScript. The build will fail if your changes don’t conform to the project style.

Check formatting:

```bash
bin/rubocop
bin/prettier
```

### Useful development tasks

#### Email previews

With the server running, visit [http://localhost:3000/rails/mailers](http://localhost:3000/rails/mailers) to preview all mailer templates, including the [account confirmation email](http://localhost:3000/rails/mailers/mailer/email_confirmation).

#### Importing gems

Import a local gem cache into your development database:

```bash
bundle exec rake "gemcutter:import:process[vendor/cache]"
```

You can point this at any directory full of `.gem` files, for example `$(gem env gemdir)/cache`. If you see "Processing 0 gems", the directory is wrong or empty. To prime the filesystem index afterwards:

```bash
bundle exec rake gemcutter:index:update
```

#### Loading production data dumps

For performance testing, download a [data dump](https://rubygems.org/pages/data) and load it with:

```bash
./script/load-pg-dump -d rubygems_development ~/Downloads/public_postgresql.tar
```

#### Pushing a gem to your local instance

```bash
RUBYGEMS_HOST=http://localhost:3000 gem push hola-0.0.3.gem
```

## Locales

Add translations to `config/locales/en.yml`, then run `bin/fill-locales` to populate the other locale files with `nil` placeholders for your new keys.