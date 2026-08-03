# User Guide

This guide covers all the features of Tab Cluster and how to use them effectively.

## Opening Tab Cluster

You have two ways to open Tab Cluster:

1. **Keyboard shortcut**: Press **Option+M** (Mac) or **Alt+M** (Windows/Linux)
2. **Extension icon**: Click the Tab Cluster icon in your Chrome toolbar, then click "Open Tab Cluster"

The keyboard shortcut is the fastest way. It will:
- Open Tab Cluster in your current window
- Pin the tab so it stays accessible
- Focus the search box so you can start typing immediately

If Tab Cluster is already open in another window, the shortcut moves it to the window you're working in.

## Understanding the Layout

Tab Cluster shows everything as **cards** arranged in responsive columns (one column on narrow screens, up to three on wide screens):

- Each **browser window** gets its own card listing its tabs. Your **current window always appears first**, at the top of the first column, and is marked "(current)".
- The **Recently Closed** card holds your closed-tab history. In multi-column layouts it sits at the top of the last column; in a single column it appears at the bottom.
- Cards keep their positions when you collapse them, so things stay where you expect them.

## Finding & Switching Tabs

The search box at the top lets you find any tab instantly.

**How to search:**
1. Just start typing - the search box is focused automatically
2. Results filter in real-time as you type
3. The first matching tab is highlighted with a dashed border
4. Press **Enter** to switch to that tab immediately

**Tips:**
- Search matches tab titles, URLs, and tab group names
- Search also digs through your entire recently-closed history - a great way to find a page you closed days ago
- Press **Escape** to clear the search
- When you reopen Tab Cluster, any existing search text is selected so you can type to replace it
- While searching, card action buttons are hidden to keep the results clean

## Managing Windows

### Switching Windows
Click on a window card's header to switch to that window.

### Closing Windows
Hover over a window card and click the **X** button in the header to close that entire window.

### Merging Windows
Want to combine tabs from multiple windows into one?

1. Click the **merge icon** (fork symbol) in the toolbar
2. Check the boxes next to the windows you want to merge
3. Click "Merge Selected"

The tabs will be combined into whichever selected window is the current one. If you don't select the current window, they'll merge into the first selected window. Tab Cluster stays focused so you can keep organizing.

## Managing Tabs

### Reordering Tabs
Drag any tab up or down within its window card to change its position.

### Moving Tabs Between Windows
Drag a tab from one window card and drop it onto another window card, or use the tab's menu (below).

### The Tab Menu
Click the **three dots** menu on any tab for the full set of actions:

- **Move to New Window** - pop the tab out into its own window
- **Move to Window** - send it to a specific window
- **Move to Group / Move to New Group** - add the tab to an existing tab group or create a new one
- **Remove from Group** - shown when the tab is currently in a group
- **Reload** - refresh the tab without switching to it
- **Pin / Unpin** - pinned tabs show a pin icon and stay at the left side of the browser
- **Close Tab**

You can also close a tab with the **X** button that appears on hover.

## Tab Groups

Tab Cluster fully supports Chrome's tab groups.

### Seeing Groups
Tabs that belong to a group show a **colored strip** along their left edge, matching the group's color in Chrome. Hover over the strip to see the group's name.

### Selecting a Whole Group
Click a group's colored strip to select (or deselect) every tab in the group at once.

### Group Actions
When all tabs of a group are selected, the bulk actions menu offers group-level operations:

- **Move to New Window / Move to Window** - relocate the whole group
- **Merge with Group** - combine this group into another group
- **Rename Group** - opens a dialog where you can also change the group's color
- **Ungroup** - dissolve the group, keeping its tabs
- **Close Group** - close every tab in the group

### Creating Groups
Use **Move to New Group** in any tab's menu to create a group - you'll pick a name and color. Add more tabs with **Move to Group**.

## Multi-Select & Bulk Actions

Need to act on several tabs at once?

1. Hover over tabs to reveal checkboxes
2. Check the tabs you want to act on
3. A blue button appears showing how many tabs are selected
4. Click it to see bulk actions:
   - Move to New Window
   - Move to Window
   - Move to Group / Move to New Group
   - Close All

Selections can span multiple windows.

## Sorting Tabs

### Sort a Single Window
1. Click the **sort icon** in a window card's header
2. Choose "By Domain" or "By Title"

### Sort All Windows
Click the **sort icon** in the main toolbar to sort tabs in all windows by domain.

## Removing Duplicates

Click the **dedupe icon** (merge arrows) in the toolbar to instantly close duplicate tabs across all windows. Only the first occurrence of each URL is kept.

You can also dedupe a single window using the icon in that window card's header.

## Recently Closed History

The "Recently Closed" card is your safety net. Tab Cluster keeps its own history of tabs you close - up to **1,000 entries** - going far beyond the couple dozen that Chrome's built-in "Reopen closed tab" remembers. The history survives browser restarts and lives entirely on your device.

### How Restore Works
- Your **most recent closes** (roughly the last 25) restore perfectly: the page comes back with its full back/forward history, pinned state, and tab group, just as if you'd pressed Cmd/Ctrl+Shift+T.
- **Older entries** reopen the page fresh at its URL - the page itself is back, but without its former back/forward history.

You don't need to think about which is which; just click and the best available restore happens.

### Restoring Tabs
- **Click** a closed tab to bring it back
- The **three-dots menu** offers more control: restore to its original location, in a new window, in the current window, or to a specific window
- **Checkboxes** let you select several closed tabs and restore them together via the bulk actions menu
- The **restore icon** in the card header restores everything currently listed into a new window (with a confirmation first)

### Browsing and Searching the History
- The card shows the **30 most recent** entries; click **"Show more"** at the bottom of the card to reveal more, 30 at a time
- The search box searches your **entire** closed-tab history, not just what's visible - type a few letters of that article you closed last week and it will surface

### Removing Entries
- The three-dots menu on each entry offers **Hide** (for recent entries) or **Delete** (for older ones) - either way, the entry disappears from the list
- Select multiple entries and use **"Remove Selected"** in the bulk menu
- The **trash icon** in the card header clears the whole history (with a confirmation - this can't be undone)
- None of this touches your browser history; it only affects Tab Cluster's own list

### What's Never Recorded
Incognito tabs, browser-internal pages (like `chrome://` settings pages), and the Tab Cluster page itself are never added to the history. Everything recorded stays in local extension storage on your machine - see [Privacy Policy](https://github.com/anglee/browser-tab-cluster/blob/main/PRIVACY_POLICY.md).

## Keyboard Navigation

Tab Cluster is designed to be fast with keyboard navigation:

| Key | Action |
|-----|--------|
| **Tab** | Move focus between window cards |
| **Arrow Up/Down** | Navigate tabs within a focused window |
| **Arrow Left/Right** | Move focus between window cards |
| **Enter** | Activate the focused tab or switch to focused window |
| **Escape** | Clear search |
| **Option+M / Alt+M** | Open Tab Cluster or focus search |
| **Ctrl+h/j/k/l** | Vim-style navigation (left/down/up/right) |

## Appearance

### Collapsing Cards
If you have many windows, collapse cards to reduce clutter:

- Click the **arrow icon** on any card to collapse/expand it
- Click the **collapse/expand icon** in the toolbar to collapse or expand all cards at once

### Theme
Click the **sun/moon icon** in the toolbar to toggle between light and dark themes. Your preference is saved automatically.

## Tips for Power Users

1. **Use the keyboard shortcut** (Option+M) - it's the fastest way to access Tab Cluster
2. **Search and press Enter** - quickly jump to any tab without using the mouse
3. **Search your closed-tab history** - closed something days ago? It's probably still findable
4. **Click a group's color strip** to grab the whole group for a bulk move
5. **Collapse windows you don't need** to focus on what matters
6. **Sort by domain** to group related tabs together
7. **Dedupe regularly** to keep tab count manageable
