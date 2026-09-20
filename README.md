# Google Summer of Code 2026

- **Project:** [Evaluating Structured Reactive Patterns in Atmos](https://github.com/labluapucrio/gsoc/blob/main/2026/ideas.md#evaluating-structured-reactive-patterns-in-atmos)
- **Organisation:** [LabLua Foundation](https://github.com/labluapucrio)
- **Contributor:** [Atharv Sawarkar](https://github.com/kboltiz)
- **Mentor:** [Francisco Sant'Anna](https://github.com/fsantanna)
- **Port:** [kboltiz/SNKRX/atmos](https://github.com/kboltiz/SNKRX/tree/master/atmos)
- **Evaluation document:** [atmos/readme.md](https://github.com/kboltiz/SNKRX/blob/master/atmos/readme.md)

## Summary

[Atmos](https://github.com/atmos-lang/atmos) compiles to Lua and extends structured programming with structured concurrency and event handling: `await`, `emit`, `par`, `watching`, `spawn`, and task pools. Its claim is that much of what game code keeps in variables (which phase an entity is in, whether it is alive, what runs after this animation) is really control-flow state, and can be written as control flow instead.

I spent the summer testing that claim by porting [SNKRX](https://github.com/a327ex/SNKRX), a shipped Lua and LOVE2D roguelite, to Atmos on pico, and writing up each system as it landed. The method follows the [Pingus case study](https://fsantanna.github.io/pingus/): find the callbacks that implement one control-flow behaviour, rewrite them with structured constructs, then measure and report the difference.

I write Lua games, so most of the patterns SNKRX uses are patterns I reach for myself. Porting them one at a time meant finding out which of my own habits are load bearing and which are bookkeeping I had stopped noticing.

## What was built

The port plays end to end:

- Main menu, options overlay, and the transitions between screens
- Shop: tiered card rolls on SNKRX's odds, gold and interest, drag to reorder the party
- Arena: the snake, its trail, wall bounces, per unit health and cooldown bars
- Enemies: seekers with steering and separation, two elite variants, elite rolls on SNKRX's per level weights
- Level flow: countdown, waves, spawn markers, pause, level clear payout, outcome screen

Four units were implemented, taken in order of increasing complexity, with the ability lifecycle revised at every step:

1. **Swordsman**, a melee area hit. The whole cast lives and dies inside one frame.
2. **Wizard**, a projectile. The cast ends but the shot is still travelling, so the shot had to become its own task.
3. **Sentry**, which builds a turret. The turret keeps firing after the cast ends *and* after the unit that built it dies, so it is spawned into the battle's pool rather than under its caster.
4. **Priest**, which needs no target at all. It addresses the party pool instead of the enemies, so each unit decides for itself what the heal means.

Each one broke an assumption the previous version had baked in, and the ability interface is the shape it is because of that sequence.

SNKRX's spawn counts, elite weights, shop odds, spring constants and animation timings are carried over unchanged, and hand tuned values are cited beside the constant. Where the two versions differ, it is structure, not retuning.

## Where Atmos shines

Five of the areas I explored are below. All ten are written up in full in the [evaluation document](https://github.com/kboltiz/SNKRX/blob/master/atmos/readme.md), with the original Lua and the Atmos side by side and permalinks into both repositories.

### 1. Elite attack phases: booleans to a sequence

Lua ([enemies.lua](https://github.com/a327ex/SNKRX/blob/master/enemies.lua)):

```lua
self.headbutt_charging = true
self.t:tween(2, self.color, {...}, math.cubic_in_out, function()
  if self.silenced or self.barbarian_stunned then return end
  self.headbutt_charging = false
  self.headbutting = true
  self.last_headbutt_time = love.timer.getTime()
  self:apply_steering_impulse(300, self:angle_to_object(main.current.player), 0.75)
  self.t:after(0.75, function() self.headbutting = false end)
end)
```

Atmos ([enemies.atm](https://github.com/kboltiz/SNKRX/blob/master/atmos/arena/enemies.atm)):

```lua
loop {
    loop on :clock { until (snake_dist(pub) <= HEADBUTT_RANGE) }
    toggle chase(false)
    watching (HEADBUTT_WINDUP) {
        ;; plant, turn to face the snake, telegraph the whole time
    }
    watching (HEADBUTT_CHARGE) {
        ;; ram on a held heading, until the duration runs out or a wall ends it
    }
    toggle chase(true)
    await(HEADBUTT_COOLDOWN)
}
```

- Three phases were carried by `headbutt_charging`, `headbutting`, and a `last_headbutt_time` subtracted from the clock every frame. All three are gone. The phase is the line the task is on.
- The booleans doubled as the re-entry guard. Nothing guards re-entry now, because the loop has not come back round yet.
- `silenced` was tested at every callback boundary, and each new way of being interrupted meant another test at each one. A single `watching` around the sequence ends whichever phase is running.
- A third writer of `headbutting` lived in the collision handler. Both endings of the ram are now written inside the block they end.

### 2. Unit lifetime: flags to task lifetime

Lua ([player.lua](https://github.com/a327ex/SNKRX/blob/master/player.lua)):

```lua
if self.hp <= 0 then
    self.dead = true
    if self.leader then self:recalculate_followers()
    else self.parent:recalculate_followers() end
end
-- and, inside recalculate_followers:
for i, follower in ipairs(self.followers) do
    follower.parent = new_leader
    follower.follower_index = i          -- rewrite state on every survivor
end
```

Atmos ([snake.atm](https://github.com/kboltiz/SNKRX/blob/master/atmos/arena/snake.atm)):

```lua
if hp <= 0 {
    table.remove(G.party, index)
    return(index)               ;; the unit's body ends here
}

loop i on :any party {          ;; each survivor adjusts only itself
    if (i < index) { set index = (index - 1) }
    until (index == 1)          ;; reaching 1 falls through to the head loop
}
```

- `dead` is gone. When the task returns, its movement, drawing, ability loop, cast pool and springs abort with it. Nothing checks a flag because nothing is left running to check one.
- `follower_index` is gone. The dying unit writes to nobody. The pool reports which index died, and each survivor decrements its own.
- `leader` is gone. Promotion is the task falling through to its next statement, so past that line nothing needs to ask whether this unit is the head.
- Six phase variables in this system become zero. This is my favourite section of the evaluation, because the Lua it replaces is code I would have written the same way.

### 3. Wave progression: a polled predicate to an awaited pool

Lua ([arena.lua](https://github.com/a327ex/SNKRX/blob/master/arena.lua)):

```lua
self.t:every(function()
  return #self.main:get_objects_by_classes(self.enemies) <= 0 and not self.spawning_enemies
end, function()
  self.spawning_enemies = true
  self.t:after((8 + (self.wave-1)*2)*0.1 + 0.5 + 0.75, function()
    self.spawning_enemies = false
  end, 'spawning_enemies')
  ...
end, self.max_waves+1)
```

Atmos ([battle.atm](https://github.com/kboltiz/SNKRX/blob/master/atmos/arena/battle.atm)):

```lua
loop i in maxWaves {
    await(WAVE_DELAY)
    await Spawn_Marker(centre.x, centre.y)
    loop _ in wave_enemies(i) {
        ;; spawn a seeker into @ENEMIES, or the elite that displaces it
    }
    await :all ENEMIES
}
;; falling out of the loop is the level being cleared
```

- "The wave is over" was written as *no enemies are alive*, which is also true while the swarm is still landing. `spawning_enemies` is the repair for that. Awaiting the pool the wave filled cannot be empty for the wrong reason, so the flag has nothing left to say.
- The flag's duration, `(8 + (self.wave-1)*2)*0.1 + 0.5 + 0.75`, is the spawn animation re-derived by hand, and the two have drifted apart: the spawn count carries a `math.min(self.loop*12, 200)` term for repeat runs and the duration does not, so past the first loop the flag clears while enemies are still arriving. Awaiting `Spawn_Marker` removes the second description entirely.
- `quitting` and a second full frame poller are gone. The end of the level is the line after the loop.

### 4. Screen and run flow: continuations to a sequence

Lua ([mainmenu.lua](https://github.com/a327ex/SNKRX/blob/master/mainmenu.lua), [arena.lua](https://github.com/a327ex/SNKRX/blob/master/arena.lua)):

```lua
Button{..., action = function()
  TransitionEffect{..., transition_action = function()
    slow_amount = 1; gold = 3; passives = {}
    run_passive_pool = {'centipede', 'amplify', --[[80 more lines]]}
    main:add(BuyScreen'buy_screen')
    main:go_to('buy_screen', 1, 0, {}, passives, 1, 0)
  end}
end}
```

Atmos ([main.atm](https://github.com/kboltiz/SNKRX/blob/master/atmos/main.atm), [arena/init.atm](https://github.com/kboltiz/SNKRX/blob/master/atmos/arena/init.atm)):

```lua
var id = await Menu()
loop {
    match id {
        :menu.arena => await Transition("starting...", [x=0.5,y=0.5], Arena)
        :menu.quit  => break()
    }
    set id = await Transition("..", [x=0.5,y=0.5], Menu)
}
```

- The destination was never called directly. It was a continuation buried under a button handler, inside a transition effect, inside a transition action. The screen sequence is now the top level of `main.atm` and reads top to bottom.
- Buttons no longer know what follows them. The menu awaits a click and picks the next screen in one place, and `Transition` takes the next activity as an argument rather than encoding it, so the effect is decoupled from what it leads into.
- The same run state was reconstructed at four independent sites, because each transition had to rebuild it on arrival. It is now `set G = new_run()`, on one line, in one place.
- Each transition also carried level, loop, units, passives, shop level and shop xp forward by hand. A level now ends by returning whether the snake survived, and the loop above it decides what that means.

### 5. Cleanup and signalling

- SNKRX's options overlay sets 25 fields to `dead = true` and `nil` on close, and every new button has to be added to both the open and the close path. In Atmos the buttons are spawned inside the overlay task, so closing it aborts them. There is no teardown path to keep in sync.
- `gold` was written from four sites with no named relationship between writers and readers. It is now one `emit :gold` with a single reader.
- The unit hit flash used to be shared state between combat and rendering. It is now an event raised by three unrelated causes (a hit, an ability firing, a wall bounce), none of which knows the colour, the duration, or that a spring is involved. Adding a fourth reason to flash adds no new writer.
- SNKRX's screens forward `update` and `draw` to eight groups every frame, each with its own speed multiplier and its own pausing rule, and entities never see a frame event directly. In Atmos a task that wants the clock awaits it, and a parent's children are reached because they are spawned inside it, so hover dispatch and pause fall out of the structure instead of a forwarding chain.

Two behaviours came up that the five patterns do not quite describe: suspending a task without aborting it, which is how the arena freezes on pause and how an enemy's chase resumes with the wander it had built up; and tasks sharing one behaviour but keeping independent lifetimes, which is how a turret's bullets each end on whichever comes first, an enemy, a wall, or their own age.

## Where Atmos pushed back

While Spring behavior conveniently became a task that existed only till its target was reached, not everything dissolved into similar control flow. These are the places the port had to work around something, or where a Lua construct survived the rewrite intact.

- **No conditional spawn.** A unit that should only start its ability loop under some condition has no direct way to say so, and the port works around it by spawning and returning early. The comment in `snake.atm` talks about this.
- **Spawn order as an invariant.** The head must be spawned before its followers, or a follower reads a trail slot that is not written yet. That holds by construction and is stated with an `assert`, not by anything the language checks.
- **One flag genuinely survived.** `needs_target` records whether an ability has to see an enemy before it fires. The priest was the first that does not, and no control-flow position expresses that, so it stayed a flag.
- **pico is small by design.** Rotating a primitive is not possible, only a layer, so the spawn marker is drawn as a crossed pair. Several helpers LOVE2D ships had to be written before the comparison could start.

## Measurements

Counted as in the Pingus study. Dense lines of code (non blank, non comment) over the whole span each section quotes: the enclosing function, callback or task, not the excerpt. *Phase vars* counts Lua variables whose only job is to record which phase the code is in. The Pingus paper calls these suspicious names: identifiers that look like verbs, statuses or counters and turn out to encode control-flow progression across callbacks.

| Feature                         | Atmos | Lua | Phase vars |
|---------------------------------|------:|----:|-----------:|
| Button encapsulation and sizing |    22 |  18 |          0 |
| Hover detection                 |    22 |  27 |          2 |
| Spring based scaling            |    41 |  23 |          5 |
| Button click action flow        |    19 |  32 |          2 |
| Transition effect control flow  |    63 |  32 |          4 |
| Snake unit state management     |    28 |  83 |          6 |
| Snake unit status signalling    |    71 |  82 |          4 |
| Elite attack phases             |    28 |  25 |          3 |
| Wave progression                |    24 |  35 |          3 |
| TOTAL                           |   318 | 357 |         29 |

- **11% fewer lines, at a ratio of 0.89.** That is the same figure Pingus reported for Céu against C++, reached at a different scale and across a different language pair. Two data points is not a trend, but landing on the Céu number was a good thing to find at the end of the summer.
- **Phase variables collapse, 29 to 4.** The four that survive are real data: a spring's position and velocity, a transition's progress, a flash colour. None of them records where the program is. This is the number I would point at first, because line count was never the interesting claim.
- **Two rows cost more, and both are library gaps.** LOVE2D ships a `Spring` class and a `Timer` with `after` and `tween`. pico ships neither, so the port wrote both. That is a missing library rather than a language result, and the table would mislead if it hid it.

## Further work

The port covers all five evaluation areas from my proposal. What is left standing, for anyone who picks it up:

- **Class and set bonuses.** The strongest case in the proposal. SNKRX adds a passive by editing a central collision handler that already has five effects inlined in it, and a signal per passive would let each one be written and read on its own. Finding out whether that is worth its indirection is exactly what this evaluation is built for.
- **The reactive slow motion system**, which exists for the level clear ramp and wants to be the general mechanism.
- **The remaining characters and elites.** The ability and enemy interfaces are settled, so these are content rather than design, and adding them is streamlined.

## Hardships

- **Coursework picked up in the second half.** University classes restarted partway through the coding period, so the later systems were built around a full timetable. Writing up each system as it landed is what made that workable, since I never had to reload one I had put down a fortnight earlier.
- **Keeping up with Atmos as it developed in parallel.** The language went through v0.6 and v0.7 over the summer, so the port tracked each release as it landed, including the change to `break()` and `await(false)`. Working against a language under active development was new to me, and it made me far more deliberate about what my code leaned on.
- **pico is deliberately small.** LOVE2D handed SNKRX a `Spring` class and a `Timer` with `after` and `tween`. Both had to be written before the interesting comparison could start, and that is why two rows of the table go the other way.
- **This was my first open source project.** I had shipped commercial Lua before but never worked in a repository other people read, and that took its own adjusting to.

## Post GSoC plans

- **Take the patterns back into my own work.** My proposal said I wanted to understand Atmos well enough to improve the Lua I write day to day, and that is the part I am most looking forward to now that I know which of my habits were bookkeeping and which were doing real work.
- **Push them into a multiplayer setting.** Lifetime and signalling get considerably harder once they cross a network boundary, and that is where I want to take structured concurrency next: a framework that beats my current one, [Andromeda](https://github.com/kboltiz/AndromedaV2).

## Acknowledgements

Thank you to Francisco Sant'Anna, who reviewed the port continuously rather than at milestones, and whose comments were consistently about whether a structure was right rather than whether it worked. Several sections of the evaluation exist because he pushed back on a version that ran fine and was still hiding a state machine in a variable. Learning a language with its author reading your code every week is an unusual way to do it, and a very fast one.

Thank you to the LabLua Foundation and to Google for the opportunity, and to [a327ex](https://github.com/a327ex) for writing a game worth taking apart.
