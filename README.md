<h1 align="center">
  <a href="https://ydah.github.io/rubocop-rspec-extra/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  rubocop-rspec-extra
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/rubocop-rspec-extra"><img src="https://img.shields.io/gem/v/rubocop-rspec-extra?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="rubocop-rspec-extra.gemspec"><img src="https://img.shields.io/badge/Ruby-2.7%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.7.0"></a>
  <a href="https://github.com/ydah/rubocop-rspec-extra/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/rubocop-rspec-extra/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/rubocop-rspec-extra/">Website</a> · <a href="https://ydah.github.io/rubocop-rspec-extra/reference/">Reference Guide</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a>
</p>

A [RuboCop](https://github.com/rubocop/rubocop) extension focused on enforcing RSpec. A place where no one is officially employed, but where useful cops can gather.

## Installation

Just install the `rubocop-rspec-extra` gem

```bash
gem install rubocop-rspec-extra
```

or if you use bundler put this in your `Gemfile`

```bash
gem 'rubocop-rspec-extra', require: false
```

## Usage

You need to tell RuboCop to load the RSpec Extra extension. There are two
ways to do this:

### RuboCop configuration file

Put this into your `.rubocop.yml`.

```yaml
plugins: rubocop-rspec-extra
```

Alternatively, use the following array notation when specifying multiple extensions.

```yaml
plugins:
  - rubocop-rspec
  - rubocop-rspec-extra
```

Now you can run `rubocop` and it will automatically load the RuboCop RSpec Extra
cops together with the standard cops.

> [!NOTE]
> The plugin system is supported in RuboCop 1.72+. In earlier versions, use `require` instead of `plugins`.

### Command line

```bash
rubocop --plugins rubocop-rspec-extra
```

### Rake task

```ruby
RuboCop::RakeTask.new do |task|
  task.plugins << 'rubocop-rspec-extra'
end
```

## The Cops

All cops are located under
[`lib/rubocop/cop/rspec/extra`](lib/rubocop/cop/rspec/extra), and contain
examples/documentation.

In your `.rubocop.yml`, you may treat the RSpec extra cops just like any other
cop. For example:

```yaml
RSpec/Extra/RestrictBlockTag:
  Exclude:
    - spec/my_poorly_named_spec_file.rb
```

## Contributing

Checkout the [contribution guidelines](.github/CONTRIBUTING.md).

## License

`rubocop-rspec-extra` is MIT licensed. [See the accompanying file](MIT-LICENSE.md) for
the full text.
