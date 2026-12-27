---
title: Install Ruby
description: Install Ruby on macOS, Linux or Windows and check that it works, the first step of the course, in about fifteen minutes.
summary: Install Ruby 3.1 or newer along with Bundler, then confirm both tools run cleanly in your terminal.
sources:
  - title: Installing Ruby
    url: https://www.ruby-lang.org/en/documentation/installation/
  - title: Bundler documentation
    url: https://bundler.io/docs.html
nav_order: 1
---
# Install Ruby

Ruby runs the tool that builds your site. In this lab you will check whether Ruby is already installed, install a current release for your operating system if needed, and verify that Bundler can manage project gems.

## 1. Check what is already installed

Open your terminal application and inspect the current Ruby and Bundler versions:

```sh
ruby --version
gem --version
bundle --version
```

> [!NOTE]
> Any Ruby version from **3.1** onward works cleanly for this course. On macOS, the pre-installed system Ruby is often older than 3.1 and lives in a protected directory, so install a newer user-managed copy instead of modifying system files.

## 2. Install Ruby for your operating system

Choose the section that matches your computer and run the commands shown.

### macOS (Homebrew)

```sh
brew install ruby
echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Linux (Debian or Ubuntu)

```sh
sudo apt-get update
sudo apt-get install -y ruby-full build-essential zlib1g-dev
```

### Windows (RubyInstaller)

Download the recommended **Ruby+Devkit** installer from RubyInstaller, run it with the default options, and let the final MSYS2 setup step complete. Open a fresh PowerShell or Command Prompt window afterward.

## 3. Install Bundler and verify

Bundler reads the project's `Gemfile` so your local build uses the exact same gem versions every time:

```sh
gem install bundler
ruby --version
bundle --version
```

> [!TIP]
> Always open a **new terminal window** after changing your `PATH`. An already-open shell keeps its previous lookup path until restarted.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `ruby: command not found` | Terminal cannot find the install directory | Restart the terminal or verify the Ruby `bin` folder is on `PATH` |
| Version is `2.6.x` on macOS | Using system Ruby instead of Homebrew Ruby | Put `/opt/homebrew/opt/ruby/bin` earlier in `PATH` |
| `Gem::FilePermissionError` | Installing gems into a system folder | Configure Bundler to install locally (`bundle config set --local path 'vendor/bundle'`) |

## Lab exercise

1. Run `ruby --version` and note the major and minor version number (for example, `3.3`).
2. Run `which ruby` (or `where ruby` on Windows) to confirm your terminal resolves the newly installed binary.
3. Run `bundle --version` to verify Bundler responds with a version number and exits with status `0`.

## Checklist

- [ ] `ruby --version` reports `3.1` or newer.
- [ ] `which ruby` points to a user-managed or updated Ruby installation.
- [ ] `bundle --version` prints an installed Bundler version.

Next, [create a site](../create-a-site/).
