# Ubuntu setup notes

## Apply tmux settings

Run commands from your home directory after reviewing each file. Back up existing settings before making changes. Install TPM.

```sh
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

In tmux, press `Ctrl+B` followed by `:` and enter `source-file ~/.tmux.conf`. You can also run this from a shell inside tmux.

```sh
tmux source-file ~/.tmux.conf
```
To install tmux plugins, press Ctrl+B and then I.


## Terminal theme and .bashrc

Review the GNOME Terminal theme installer before running it.
```sh
sudo apt-get install dconf-cli
git clone https://github.com/dracula/gnome-terminal
cd gnome-terminal
./install.sh
```

At the top of `.bashrc`, set the terminal type.
```sh
export TERM=xterm-256color
```

Optional aliases

```sh
alias vi='nvim'
alias tmux="TERM=xterm-256color tmux"
```

The original VNC alias allowed remote connections. Keep VNC bound to localhost unless you have configured secure remote access.

## inputrc settings

To limit the change to your account, put `set completion-ignore-case On` in `~/.inputrc`. This command changes it for all users.

```sh
echo 'set completion-ignore-case On' | sudo tee -a /etc/inputrc
```

## Ubuntu mirrors

These examples edit a legacy Ubuntu sources list in place. Check the mirror and keep a backup. Skip this section on systems using deb822 sources.

```sh
sed -i 's/kr.archive.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
sed -i 's/us.archive.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
sed -i 's/archive.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
sed -i 's/security.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
sed -i 's/extras.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
```

## Terminal color

https://draculatheme.com/gnome-terminal
