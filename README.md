# TabTray's .files
my Linux configuration files, shoved into a git repository for whenever i inevitably mess something up and need to look back on my decisions

this also contains some small shell scripts in .local/bin i made to automate some annoying things, but they suck really bad dont use them

## using

there are multiple methods of applying these config files, but i'll only cover stow here since it's the most efficient method that i know of and this repo is set up specifically for it.

first, clone this repo to a folder in your home directory. the name doesnt matter.

then, to use stow to apply the config files listed in this repo, simply do: 

```
$ stow <REPO_DIRECTORY_LOCATION>
```

by default, stow will symlink all the files in the chosen directory to the directory's parent directory. it ignores things that you probably dont want to symlink and folders in the chosen folder will be merged with ones that already exist.

to un-symlink these config files, you can use the `-D` option:

```
$ stow -D <REPO_DIRECTORY_LOCATION>
```

## couldn't include

unfortunately, some applications REALLY don't like symlinks and will do everything in their power to make you suffer if you use them, so these configurations will have to be set manually.

### kde plasma

kcminputrc:

```
[Keyboard]
RepeatDelay=350
RepeatRate=30

[Libinput][7805][11745][ROCCAT ROCCAT Burst Pro]
PointerAcceleration=0.200
PointerAccelerationProfile=1
ScrollFactor=3
```

power management:

when inactive = sleep after 15 min

auto dim = 5 min

turn off screen = 10 min | when locked = 1 min

there are definitely more settings that i'm missing here but i'll add them as i go.

### vencord/vesktop

important plugins:

- CrashHandler
  + Attempt To Prevent Crashes
- DisableCallIdle
- FakeNitro
  + Enable Emoji Bypass
  + Enable Sticker Bypass
  + Enable Stream Quality Bypass
- FavoriteGifSearch
- GifPaste
- MemberCount
  + Tool Tip
  + Member List
  + Voice Activity
- MessageLogger
  + Log Deletes
  + Log Edits
  + Ignore Bots
- NoUnblockToJump
- RelationshipNotifier
  + Notices
- ShowMeYourName
- SilentTyping
  + Show Icon
- ValidUser
- ViewIcons
- VolumeBooster
- YoutubeAdblock

## what is packages.txt?

> [!CAUTION]
> in my testing, it hasn't caused any problems, but beware as this will reinstall EVERY package that matches any package in the list, even system integral packages such as pacman.

a list of every package i have installed on arch linux, to ease reinstalling.

to use, run the following command (assuming same working directory as the file):

```
sudo pacman -Syu $(cat packages.txt)
```

if you want to update the list with your current installation, run:

```
pacman -Qq > packages.txt
```

and the file should work with pacman when concatenated
