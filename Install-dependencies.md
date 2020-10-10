## Dependencies

1. https://github.com/koekeishiya/yabai (`brew install yabai`) ([install guide](https://github.com/koekeishiya/yabai/wiki/Installing-yabai-(latest-release)))
2. https://github.com/Hammerspoon/hammerspoon (`brew cask install hammerspoon`) ([getting started guide](https://www.hammerspoon.org/go/))
3. https://github.com/stedolan/jq (`brew install jq`)

---

### Configure `yabai` stacks

You're free to bind yabai commands using your favorite key remapper tool ([skhd](https://github.com/koekeishiya/skhd), [Karabiner Elements](https://karabiner-elements.pqrs.org/), and even [Hammerspoon](https://www.hammerspoon.org/) are all viable options).


That said, you're _probably_ using [skhd](https://github.com/koekeishiya/skhd). 

If so, now is a good time to map keys for navigating and manipulating yabai stacks:

```sh
# Focus window up/down in stack
ctrl - n : yabai -m window --focus stack.next
ctrl - p : yabai -m window --focus stack.prev

# Add the active window  to the window or stack to the {direction}
# Note that this only works when the active window does *not* already belong to a stack
cmd + ctrl - left  : yabai -m window west --stack $(yabai -m query --windows --window | jq -r '.id')
cmd + ctrl - down  : yabai -m window south --stack $(yabai -m query --windows --window | jq -r '.id')
cmd + ctrl - up    : yabai -m window north --stack $(yabai -m query --windows --window | jq -r '.id')
cmd + ctrl - right : yabai -m window east --stack $(yabai -m query --windows --window | jq -r '.id')
```

---

**[Next: Install stackline →](https://github.com/AdamWagner/stackline/wiki/Install-stackline)**
