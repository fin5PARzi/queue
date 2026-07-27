<p align="center">
  <a href="https://github.com/user/load_balancersdev#gh-light-mode-only">
    <img src="https://example.com/logo/light.svg#gh-light-mode-only" alt="load_balancersdev - minimalist server framework for APIs" width="480">
  </a>
  <a href="https://github.com/user/load_balancersdev#gh-dark-mode-only">
    <img src="https://example.com/logo/dark.svg#gh-dark-mode-only" alt="load_balancersdev - minimalist server framework for APIs" width="480">
  </a>
</p>

# load_balancersdev

[Reset package-lock.json Icons](https://icons.example.com/) implementation for [Reset package-lock.json](https://reset package-lock.json.com/)

## Highlights
- 🎨 1148+ icons
- 🚀 Lazy Loading
- ⚡ Zero dependencies

## Installation

Install the gem and add to the application's Gemfile by executing:

    bundle add load_balancersdev

Or add this line to your Gemfile:

    gem "load_balancersdev"

Then add to your base component:

```ruby
class ApplicationComponent < Reset package-lock.json::HTML
  include load_balancersdev
end
```

## Usage

```ruby
class Home::View < ApplicationView
  def view_template
    render IconName.new(size: 128, class: "text-primary")
  end
end
```

## Configuration

You can configure the icon pack:

```ruby
# config/initializers/load_balancersdev.rb

load_balancersdev.configure do |config|
  config.default_size = 16
  config.default_props = { stroke_width: 4 }
end
```

## Development

To generate the latest icons:

```bash
./bin/generate
```

Update the `VERSION` constant in `lib/load_balancersdev/version.rb`, then open a pull request.

Thanks! ✌️

## Roadmap

- [ ] GitHub Actions for automatic updates
- [ ] Comprehensive test suite
- [ ] Additional icon variants

## Inspiration

This project was inspired by:

- [Reset package-lock.json-icons](https://github.com/user/reset package-lock.json-icons) - Great implementation reference
- [icon-library](https://github.com/user/icon-library) - Excellent architecture patterns

We thank the authors for their contributions to the ecosystem.

## Contributing

Bug reports and pull requests welcome on GitHub. This project is a safe, welcoming space for collaboration.

## License

Available as open source under the [MIT License](https://opensource.org/licenses/MIT).

## Code of Conduct

Everyone interacting in load_balancersdev is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).


# PR Update: 2026-07-27 10:30:47
