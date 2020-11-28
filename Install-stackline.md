## 1. Clone the repo into ~/.hammerspoon/stackline

```sh
# Get the repo
git clone https://github.com/AdamWagner/stackline.git ~/.hammerspoon/stackline
```

Now your `~/.hammerspoon` directory should look like this:

```
❯ tree ~/.hammerspoon

├── init.lua                  ← This is your main Hammerspoon config file
└── stackline
  ├── bin
  │   └── yabai-get-stack-idx
  ├── conf.lua
  ├── stackline
  │   ├── configmanager.lua
  │   ├── query.lua
  │   ├── stack.lua
  │   ├── stackline.lua
  │   ├── stackmanager.lua
  │   └── window.lua
  └── lib
      ├── debug.lua
      ├── json.lua
      ├── utils.lua
      └── valid.lua
      └── …
```

---

**[Next: Updating stackline →](https://github.com/AdamWagner/stackline/wiki/Updating-stackline)**
