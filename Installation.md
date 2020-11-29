## Getting started with stackline

Installing stackline is a two-step process.

1. [Install & configure stackline dependencies](https://github.com/AdamWagner/stackline/wiki/Install-&-configure-dependencies)
2. [Install stackline](https://github.com/AdamWagner/stackline/wiki/Install-stackline)


If you already have `jq`, `yabai`, `Hammerspoon`, and the `Hammerspoon CLI` installed, then you can skip reading the pages above and simply:

```sh
# Get the repo
git clone https://github.com/AdamWagner/stackline.git ~/.hammerspoon/stackline

# Make stackline run when hammerspoon launches
echo 'stackline = require "stackline.stackline.stackline"' >> ~/.hammerspoon/init.lua
```

---

**[Next: Install dependencies →](https://github.com/AdamWagner/stackline/wiki/Install-&-configure-dependencies)**
