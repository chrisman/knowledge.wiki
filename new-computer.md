> a migration journal

## Goal

1. Keep track of what it takes to set up a new computer

2. Don't just start reinstalling everything you had. Treat this as an opportunity to simplify, to throw everything out and only add stuff back as you truly need it.

## Changelog

1. Set up a new macbook pro in [January 2019](https://github.com/chrisman/knowledge/wiki/new-computer/45bc93a4a03e5a7a093563c980147a4542a5b900)
2. Wiped and set up same macbook pro April 2020: pretty much the same process. very minor changes.
3. New work computer December 2020

## Journal

### Day One ###

I just got a new computer! This is what I did!

1. keyboard and trackpad: install colemak, remove qwerty, tap to click, caps lock to ctrl

2. Look and feel: dark mode, hide dock, hide menu bar

2. Package management: [Install homebrew](https://brew.sh/)

    - side effect: this installs xcode command line tools. 
    - note: had to run the installer a second time before it "took". Network error?

2. Window management: [Rectangle] is the successor to spectacle

2. Browsers: open Safari to download Firefox. Never open Safari again.

    - Settings: search with ddg. never ask to remember passwords.
    - Essential plugins: vimium, ublock origin, keepassxc
    - other / work plugins: vuejs dev tools

3. Passwords:

    - `brew cask install keepassxc`
    - download keyfile
    - setup browser plugin

3. Shell:

    - zsh is the default shell now, so that's cool.
    - [oh-my-zsh](https://ohmyz.sh/#install)

3. Keys: get keys from backup

4. Dev tools

    - [dotfiles](https://github.com/chrisman/dotfiles)
    - vim: `brew install neovim`, install [Plug](https://github.com/junegunn/vim-plug#neovim), `:PlugInstall`
    - `brew install tmux` and watch it break its own config YET AGAIN. suggestion: get this version working, and then never install a newer version of tmux ever again.
    - `brew install mosh`
    - [install nvm](https://github.com/nvm-sh/nvm#installing-and-updating), install current LTS node.
    - terminal: use Option as Meta key (whyyy is this not the default)
    - `brew install the_silver_searcher`

4. Other:

    - `brew install slack`
    - my old standby Licecap doesn't work on Catalina, so `brew cask install kap`

4. Later:

    - brew install entr
        - btw, entr: https://jvns.ca/blog/2020/06/28/entr/
    - brew cask install spotify
    - brew install pandoc
    - brew cask install caffeine
    - brew install lua luarocks


