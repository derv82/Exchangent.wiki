I don't have any OSX machines to run XCode, so I'm left with:

1. Using a VirtualMachine running OSX, or
2. Developing the tweak on the iPhone itself.

I opted for number 2 after seeing so many guides posted to /r/jailbreak about "Theos" and how it's possible to write, compile, and release tweaks on your iPhone.

### THEOS (and Logos)

Just read these:
* http://iphonedevwiki.net/index.php/Theos
 * *Theos is a cross-platform suite of development tools for managing, developing, and deploying iOS software without the use of Xcode. It is an important tool for people building extensions (tweaks) for jailbroken iOS; most extension developers use Theos.*
* http://iphonedevwiki.net/index.php/Logos
 * *Logos is a component of the Theos development suite that allows method hooking code to be written easily and clearly, using a set of special preprocessor directives.*

### SSH Access

I hate the touchscreen keyboard. So first, I need to be able to SSH into my phone from my computer.

I installed OpenSSH via Cydia, and also installed "SSH Toggle (Flipswitch)" which 1) disables SSH after a reboot, and 2) makes it easy to enable/disable SSH later.

### iOS Toolchain, CA Certs, Theos, etc.

I followed the guide from the Theos repo, which seemed to be the most up-to-date guide: https://github.com/theos/theos/wiki/Installation

I had some problems while installing, and at certain stages of development. Just google the Theos error messages (if you get any) and you should be able to figure it out.

I had to install `Toolchains and SDKs for the platforms you intend to build for`. I used CoolStar's iOS Toolchain (recommended by the guide) and found some SDKs at https://github.com/theos/sdks

### IPPeek

Since I needed to SSH into my phone, and since I didn't want to look up my phone's IP address every time, I installed "IPPeek" which shows your current IP address in the status bar after an Activator gesture.

### VIM!

I used VIM as a text editor. You should too.

### Bash shortcuts.

I edited my bash profile file at `~/.profile` so I get this at every startup:

```bash
# Theos
export THEOS=/private/var/theos

# 256 color terminal
export TERM='xterm-256color'

# Defaut prompt
#export PS1="\h:\w \u\$"

# Custom prompt, super colorful
export PS1="\[\033[35m\]\t\[\033[m\]-\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\$ "

# Only press tab once for completion
bind 'set show-all-if-ambiguous on'

# Shortcut to make a package and install it for Theos
alias mpi="make package install"
```

I also setup my `~/.vimrc` and `~/.vim/colors/` to make development less-painful.

## nic.pl

This script (included with Theos) generates skeleton packages for you, such as tweaks, preference bundles, etc. Most of the files in this (Exchangent) repository were generated using `nic.pl`, and all I did was modify the contents of some of the files to get the tweak to do what I wanted.

## Some examples to grok Theos

See https://github.com/codyd51/Theos-Examples
* Decent examples with documentation on the Logos code, in Theos-generated projects.

There's TONS of guides on setting up your first tweak using Theos. For example:
* https://www.andyibanez.com/create-mobilesubstrate-tweaks-ios/
* http://www.thinktank.news/how-to/tweak-development/popuponstart/
* etc.

I created a test app (following [Theos-Examples/unlockchanger](https://github.com/codyd51/Theos-Examples/tree/master/unlockchanger)), got it compiling, and installed.

Now I'm ready to write code for *my* tweak.