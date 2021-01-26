### Using it with auto cd:

https://blog.confirm.ch/zsh-tips-changing-directories/

```
setopt auto_cd
```


### Installing the best ZSH command tools:
Oh-My-ZSH: https://www.seeedstudio.com/blog/2020/03/06/prettify-raspberry-pi-shell-with-oh-my-zsh/
```
Firstly, you have to install zsh to replace bash.

sudo apt-get install zsh
Then set zsh as default shell

chsh -s /bin/zsh 
But by now, the shell terminal still looks not cool. Let’s use oh-my-zsh to prettify it. Firstly, install it from GitHub through wget

sh -c "$(wget https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
Now restart the terminal you’ll see something different, something much cooler than the original bash shell. You can also switch to other themes according to the official zsh instructions here.

As for me, I’m using the “Agnoster” theme so I can see Git Status. And this is not enough. Let’s make the zsh shell more developer friendly with auto-suggestion and syntax highlights.

Firstly, install the plugins under zsh plugin folder.

git clone git://github.com/zsh-users/zsh-autosuggestions $ZSH_CUSTOM/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
Then add it into your .zshrc file

vim ~/.zshrc
plugins=(git zsh-autosuggestions autojump zsh-syntax-highlighting)
Now restart the terminal and enjoy coding with shell!
``` 

Plugins for zsh

1. https://medium.com/@caulfieldOwen/youre-missing-out-on-a-better-mac-terminal-experience-d73647abf6d7

```
git clone https://github.com/denysdovhan/spaceship-prompt.git "$ZSH_CUSTOM/themes/spaceship-prompt"
```

Symlink spaceship.zsh-theme to your oh-my-zsh custom themes directory:
```
ln -s "$ZSH_CUSTOM/themes/spaceship-prompt/spaceship.zsh-theme" "$ZSH_CUSTOM/themes/spaceship.zsh-theme"
```


Set `ZSH_THEME="spaceship"` in your .zshrc ‘s “theme” section.

### Install the themes: 

 read the above website and follow the here link listen in thenactual website

use Powerline:
https://github.com/spaceshiptrip/powerline