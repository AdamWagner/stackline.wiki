## What is stackline & why would I want to use it?

Consider a browser window with many tabs.

A tabbed user interface consists of a collection of windows that occupy the same screen space. Only _one_ tabbed window may be visible at any given time, and it's the user's job to specify the 'active' window.

Tabbed interfaces provide visual indicators for each tab. The indicators are relatively small, so they can be visible at all times. Each indicator _identifies the contents of a window_ & _communicates its position relative to the active window_.

A 'stack' provides a generalized subset of a tabbed UI: it enables multiple to windows to occupy the same screen space, and provides mechanisms to navigate its member windows. It also provides mechanisms to add & remove windows from the stack.

Stacks are a recent addition (June 2020) to the (_excellent!_) macOS tiling window manager [koekeishiya/yabai,](https://github.com/koekeishiya/yabai,) and visualization UI is not yet in-the-box.

Enter stackline, which adds non-obtrusive visual indicators to yabai'e 's stacking functionality.

![stackline-demo](https://user-images.githubusercontent.com/1683979/90967233-08f6bc00-e491-11ea-9b0a-d75f248ce4b1.gif)


## Features

- 🚦 **See your stacks**. Window indicators show you which BSP leaves are stacks & how many windows each stack contains
- 🔦 **App icons**. Toggle icons on to know exactly which apps are stacked where. Toggle icons off and get a slim minimalistic indicator that doesn't get in the way.
- 🧘‍♂️️ **Smart positioning**. Whichever mode you prefer, indicators always stay out of the way on the "outside" edge of the window (the edge nearest the edge of the screen)
- 🧮 **Always in sync**. stackline keeps track of stacks as you move between spaces, resize windows, and add or remove stacks.
- 🕹️ **Flexible control**. Control stackline via shell commands, or access the instance directly via Hammerspoon.

<table>
<tbody>
<thead>
 <th>Icon indicators…</th>
 <th>…or minimal indicators</th>
</thead>
  <tr>
    <td>
       <img src="https://user-images.githubusercontent.com/1683979/90966909-1ad66000-e48d-11ea-9f64-7708a9e1d149.png"/>
    </td>
    <td>
       <img src="https://user-images.githubusercontent.com/1683979/90966912-1dd15080-e48d-11ea-9890-3e10ea7ce397.png"/>
    </td>
  </tr>
</tbody>
</table>



## Help us get to v1.0.0!

Give a ⭐️ if you think (a more fully-featured version of) stackline would be useful!

---

**[Next: Contributors →](https://github.com/AdamWagner/stackline/wiki/Contributors)**
