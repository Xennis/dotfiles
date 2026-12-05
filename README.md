# Xennis's Dotfiles

## Installation

```sh
git clone --recurse-submodules https://github.com/Xennis/dotfiles ~/dotfiles
cd ~/dotfiles
./setup.sh
```

[Install oh-my-zsh](https://ohmyz.sh/#install). Then clone plugins
```
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

#### Dependencies

* git: vim, meld
* zsh: fonts-powerline

## Resources

* Setup script based on [Nick Plekhanov's dotfiles](https://github.com/nicksp/dotfiles/)
* Color scheme from
  * Terminator: [Solarized terminator colors](https://github.com/ghuntley/terminator-solarized)
