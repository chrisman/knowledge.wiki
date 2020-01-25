> a migration journal

## Goal

1. Keep track of what it takes to set up a new computer

2. Don't just start reinstalling everything you had. Treat this as an opportunity to simplify, to throw everything out and only add stuff back as you truly need it.

## Journal

### Day One ###

I just got a new computer! This is what I did!

1. Fixed the keyboard: install colemak, remove qwerty.

2. Trackpad prefs: tap to click!

1. Installed some system updates and installed xcode while I was at it.

2. Install homebrew

2. Installed spectacle.app to get some gosh dang window management. How does macos not have any gosh dang window management!

3. Ohhh, modifier keys: map caps lock to ctrl

4. Change the computer name from the mangled garbage this computer arrived with so I don't have to look at it in my bash prompt. Realize that that doesn't change the host name, so decide to just change the prompt instead of changing the host name. Realize that macos doesn't use `.bashrc` but `.bash_profile`.

5. Browsers
	- Install Firefox and Chrome
	- Additional setup:
		- block trackers
		- don't save passwords
		- set handlers for mailto: etc
		- extensions
			- vimium
			- keepassxc
			- ublock origin

6. passwords
	- keepass: `brew cask install keepassxc`
	- Dropbox (for syncing my password file): dropbox is now restricted to 3 devices??

8. set a touch ID. think about the touch bar...

7. keys
	- create new ssh key, add to github
	- ssh (tilde.town)
		1. copy new public key to old computer
		2. check that remote .ssh/authorized_keys was empty
		3. scp ~/.ssh/newkey.pub host:~/.ssh/authorized_keys
		4. ssh name@host.com from new computer

7. brew install mosh, brew install tmux

8. Hide dock, hide menu

9. Terminal: use option key as meta key

### day two ###

10. project specific stuff
	- brew isntall rvm
		- brew install gpg
	- brew install yarn
	- brew install redis, brew services start redis
	- brew install postgresql, brew services start postgresql

11. configs
	- bash_profile: alias ls="ls -FG"

12. used zsh for the first time for some better autocomplete when trying to quickly edit files. first time I felt tempted so far to switch back to zsh from the default bash

13. more project stuff
	- nvm: nvm install lts
	- cmake

### much later ###

- keybase
- VLC: `brew cask install vlc`
- caffeine: `brew cask install caffeine` - because my screen keeps dimming during video calls
- fira code: `brew tap homebrew/cask-fonts && brew cask install font-fira-code` - monospaced code font with ligatures
- zsh and omz: https://github.com/robbyrussell/oh-my-zsh --- neeeeded some zsh autocomplete, omz themes (git branches, etc) and aliases (git, primarily)
- diff-so-fancy: better git diffs
