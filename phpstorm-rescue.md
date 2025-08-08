# PHPStorm Rescue Guide: One last attempt to make it work

*For those who've tried twice and still feel stuck*

## Why PHPStorm setup keeps failing

Even with expert help, PHPStorm setup fails because:

1. **The defaults are hostile** — It assumes you want everything turned on
2. **Settings don't stick mentally** — 500+ preference screens mean you forget what you changed
3. **It fights muscle memory** — Your shortcuts from other editors half-work, creating confusion
4. **Performance degrades over time** — Starts OK, gets slower as projects grow
5. **The "expert" probably loves complexity** — They've Stockholm syndrome'd into thinking 50 panels is normal

## The minimal PHPStorm experiment

Let's try ONE more time, but different. Strip it down to Sublime-level simplicity:

### 1. Nuclear option: Reset everything
- Delete `~/Library/Application Support/JetBrains/PhpStorm*`
- Delete `~/Library/Caches/JetBrains/PhpStorm*`
- Fresh start, no old baggage

### 2. Immediately turn off what you don't need

**First launch priorities:**
- [ ] Skip all plugin suggestions
- [ ] Choose "Darcula" or "Light" theme (not the new UI)
- [ ] Disable AI Assistant immediately
- [ ] Turn off all tool windows except Project

### 3. Make search actually work

**The indexing problem:**
- [ ] Right-click node_modules → Mark Directory as → Excluded
- [ ] Same for vendor, .next, dist, build
- [ ] Settings → Directories → Add all build folders to Excluded
- [ ] This can cut indexing time by 80%

**Fix search shortcuts:**
- [ ] Double-tap Shift → Uncheck everything except "Files"
- [ ] Now it's just file search, not "search everything in the universe"

### 4. Simplify the UI

**Distraction-free mode attempt:**
- [ ] View → Appearance → Enter Distraction Free Mode
- [ ] But this hides too much, so instead...

**Manual minimalism:**
- [ ] Close all tool windows (each has an X)
- [ ] View → Appearance → Tool Window Bars → OFF
- [ ] View → Appearance → Navigation Bar → OFF
- [ ] Now you just have editor and tabs

**Get your sidebar back:**
- [ ] Cmd+1 toggles Project panel (only when needed)
- [ ] Make it narrower - drag the edge

### 5. Fix the keyboard shortcuts

**Just make it work like Sublime/VSCode:**
- [ ] Settings → Keymap → Choose "VS Code" or duplicate "Default"
- [ ] Add these crucial ones:
  - Cmd+P → Navigate → File (not the default mess)
  - Cmd+D → Find → Select Next Occurrence
  - Cmd+Shift+P → Navigate → Search Everywhere (but filtered to Actions)

### 6. Turn off the nagware

**Disable inspections that annoy:**
- [ ] Settings → Editor → Inspections
- [ ] Change profile to "Syntax" (turns off opinions, keeps errors)
- [ ] Or disable one by one as they annoy you

**Stop the yellow everywhere:**
- [ ] Settings → Editor → General → Errors and Warnings
- [ ] Turn "Autohighlight usages" OFF

### 7. Make it fast(er)

**Memory (if you have RAM to spare):**
- [ ] Help → Change Memory Settings → 4096 MB
- [ ] Requires restart

**Disable what's slow:**
- [ ] Settings → Plugins → Disable anything you don't recognize
- [ ] Keep: PHP, Database Tools, Git
- [ ] Disable: Everything else until you need it

## The reality check

After all this, PHPStorm will be:
- Faster, but not Sublime fast
- Simpler, but not Zed simple
- More familiar, but still complicated

**The honest question:** If you have to work this hard to make it tolerable, is it worth it?

## When to give up on PHPStorm

If after this attempt you still feel:
- Claustrophobic looking at it
- Slow when searching files
- Confused about where settings are
- Like you're fighting the tool
- **You're using another editor to actually write code** — This is the biggest red flag

### The "Sublime for writing, PHPStorm for formatting" pattern

If you're doing this, you've already decided. Your brain wants Sublime's speed and simplicity. You're just using PHPStorm as an expensive formatter. This is like:
- Buying a Swiss Army knife but only using the toothpick
- Owning a food processor but only using it to store leftovers
- Having a smartphone but only using it as an alarm clock

**Just set up formatting in Sublime instead!** It takes 10 minutes and saves you from app-switching forever.

## The escape path

If this rescue attempt fails:
1. **Keep PHPStorm installed** — Use it only for complex debugging when needed
2. **Use Zed/Sublime daily** — For actual writing and thinking
3. **Don't feel bad** — Tools should work for you, not the other way around

Remember: The best editor is the one that gets out of your way. If PHPStorm won't get out of your way even after simplification, it's time to move on.