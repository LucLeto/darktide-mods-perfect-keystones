# darktide-mods-perfect-keystones
Perfect Keystones adds a small ring around the crosshair that tracks your class **keystone**: how long a timed effect still runs, how many stacks you hold and when the next one will expire, how far a resource has built up before an activation, the mode a keystone is in, Until Death's protection and cooldown, Lone Wolf's time to the next Blitz charge, and the Faith left while Miraculous Resilience keeps you alive. The game's buff bar shows the same effects as small icons at the edge of the screen; the ring puts them where you are already looking.

It tracks 26 keystones across all eight classes, and the Sister Novitiate's Miraculous Resilience talent. Go Get 'Em! and Unleashed Brutality, the Arbitrator's Cyber-Mastiff keystones, have nothing to track and are ignored.

The mod is purely visual. It never changes buffs, procs, cooldowns or inputs: it only reads your character's buffs, its talent resource and inventory, your Blitz charges and your Faith. Its one hook only notes when you use an ability, such as an Act of Faith, after the game has handled it, and changes nothing.

The rings follow the look of [Perfect Thrust](https://github.com/LucLeto/darktide-mods-perfect-thrust), in its segmented or smooth style, and both mods can run at the same time (see [Perfect Thrust](#perfect-thrust)). With [UI Throttle](https://www.nexusmods.com/warhammer40kdarktide/mods/1386) installed, the rings keep updating every frame (see [UI Throttle](#ui-throttle)).

## Display

The rings sit around the crosshair, made of the same square segments as Perfect Thrust's ring, or drawn as continuous bands with the `Smooth` ring style (see [Ring styles](#ring-styles)). Either way a ring fills clockwise from 12 o'clock; a timed effect starts as a full ring that empties **counter-clockwise** back toward 12 o'clock as its time runs out. Colours shown are the defaults (see [Colors](#colors)):

| What the keystone shows | Ring |
| --- | --- |
| Timed active effect | Full purple ring that empties counter-clockwise; it turns red-orange for the last 25 % of the duration, and fills again when the effect is refreshed |
| Stacks that expire one at a time | Each held stack fills its share of the ring; only the share of the **next** stack to expire turns from purple toward red-orange as its timer runs down. The filled area only shrinks when a stack is actually lost |
| Stacks with one shared timer | Each held stack fills its share; as the shared timer runs down, the filled area turns red-orange from its end back toward 12 o'clock, **segment by segment** (in one continuous sweep with the smooth style). When all of it has turned, the stacks are lost. A refresh turns it purple again; with more stacks, the filled area is larger and turns faster |
| Stacks or resources without a timer | Each held stack fills its share, in whole steps |
| Cooldown, next Blitz charge | Light blue ring that empties counter-clockwise |
| Stack being restored (Feel No Pain, Focus Target!) | The next stack's share fills in light blue over the restore interval and turns purple when the stack returns |
| Current mode (Sainted Reliquae) | Full ring in the mode's colour. An empowered mode empties counter-clockwise in its colour until the empowerment ends. A mode you left whose effect lingers takes the start of the ring in its own colour, half of it at first, and empties counter-clockwise until its effect ends. By default the ring fades out 2 s after a change |
| Effect that lasts while a resource drains (Miraculous Resilience) | Ring filled by the resource left, light blue by default (see [Colors](#colors)); it turns red-orange below the near-expiry share and shows no time |
| Nothing to show | Hidden |

A ring pulses briefly when an effect activates, is refreshed, switches to its cooldown or reaches its maximum stacks, and when a mode changes or becomes empowered or, for Sainted Reliquae, with each Act of Faith. Optionally it can also pulse on every stack change, and show the stack count right of the rings and the remaining seconds left of them, each label movable with its own offsets. The inner ring's labels sit just below the rings' centre line, the outer ring's just above it.

### Ring styles

`Segmented`, the default, draws each ring as 48 square segments. `Smooth` draws each ring as one continuous band in the same colours, with each edge softened by two half-pixel strips, 75 % of the colour's alpha inside the edge and 25 % outside it, which reads better at low resolutions. Both styles show the same states, sizes, pulses and labels. In the smooth style, shares and timers are shown at their exact size instead of in whole segments: one stack of 25 takes exactly a 25th of the ring, a shared timer's colour sweeps back continuously, and a very small remainder shrinks to nothing instead of keeping one segment lit. The pulse thickens the band. The smooth style uses no drawing mask, so it works next to Perfect Thrust's smooth ring and other HUD mods (see [Perfect Thrust](#perfect-thrust)).

### Two rings

Three classes can take a second keystone, or a talent tracked like one, next to their main keystone. Each then has its own fixed ring:

| Class | Inner ring | Thin outer ring |
| --- | --- | --- |
| Zealot | Blazing Piety, Martyrdom or Inexorable Judgement | Until Death |
| Arbitrator | Execution Order, Terminus Warrant or Forceful | Lone Wolf |
| Sister Novitiate | Sainted Reliquae, God Emperor's Beacon or Auto-Chastise | Miraculous Resilience |

Both rings are tracked and drawn independently: one never hides, replaces or resets the other, and a ring that hides leaves the other exactly where it is. Every other class has one keystone and uses the inner ring only.

Until Death, Lone Wolf and Miraculous Resilience each have a `Ring position` setting. Set to `Inner ring`, the second keystone swaps places with the main keystone, which then uses the outer ring. Each ring keeps its own size, thickness and label position.

## What it tracks

Every value is read from the game while you play: stack counts, maximums and durations come from your actual buffs, and a few timers the buffs do not carry, such as Sainted Reliquae's, from the game's talent settings, so talent upgrades that raise a maximum or lengthen a timer are followed without a per-talent list. A keystone only shows a ring while it is part of your build, and only when its checkbox is on. The rings work in missions, the Psykhanium and the training grounds; in the Mourningstar, where your talents are active as well, they stay hidden. While you are captured and wait to be rescued, both rings hide, as the game's own ability displays do, and return once you are free.

### Tracking models

| Model | Meaning | Keystones |
| --- | --- | --- |
| Timed buff | One buff with a remaining time; a refresh restarts it | Execution Order |
| Individual stack decay | Stacks expire one at a time on a timer that restarts after every gain or loss | Marksman's Focus, Warp Siphon, Disrupt Destiny, Forceful, Chemical Dependency, Redline Capacitors, Auto-Chastise |
| Shared refreshable timer | All stacks expire together when their common timer runs out; gaining a stack refreshes it | Heavy Hitter, Burst Limiter Override, Vulture's Mark |
| Discrete stacks | Held stacks or resources without a timer | Focus Target!, Martyrdom, Feel No Pain, Empowered Psionics, Flensing Protocols |
| Hybrid | A resource builds up; once the timed active buff runs, its remaining time takes priority and the rebuilt resource stays hidden until it ends | Weapons Specialist, Blazing Piety, Inexorable Judgement, Terminus Warrant, Adrenaline Frenzy, Power Overload, God Emperor's Beacon (its stacks also share one refreshable timer) |
| Proc cooldown | A protection countdown, then its cooldown | Until Death |
| Next-charge replenishment | The time until the next automatic Blitz charge | Lone Wolf |
| Mode | The current mode, which has no timer, in its own colour; an empowered mode counts down its empowerment, and a mode that was left lingers with its remaining time | Sainted Reliquae |
| Draining resource | An effect that lasts until a resource runs out: the resource left, without a time | Miraculous Resilience |
| Ignored | Cyber-Mastiff keystones with nothing to track | Go Get 'Em!, Unleashed Brutality |

### Keystones

| Class | Keystone | The ring shows | Visible |
| --- | --- | --- | --- |
| Veteran | Marksman's Focus | Held stacks (10, or 15 with the upgrade); the next stack's share warns before it decays | With stacks |
| Veteran | Focus Target! | Held tagging stacks (4, or 6 with the upgrade), in whole steps; the next stack's share fills in light blue over its 1.5 s build-up, regained stacks sweep in | Below the maximum, including 0 (or always) |
| Veteran | Weapons Specialist | The active buff of the wielded weapon's remaining time; otherwise the resources stored for your next weapon switch; new resources sweep in | With a buff or resources (or only below a full pool) |
| Zealot | Until Death | Outer ring: the protection's countdown after it saved you (8 s), or after your combat ability with the Zealous Pilgrim modifier (4 s), then the cooldown in the cooldown colour | During a protection, and until it is ready again |
| Zealot | Blazing Piety | Fury (25) before activation; while the personal buff runs, its remaining time | With Fury or the buff |
| Zealot | Martyrdom | Stacks from missing wounds against the keystone's maximum of 5, so a full ring always means full strength; new stacks sweep in | With stacks (or only below the maximum) |
| Zealot | Inexorable Judgement | Held Momentum (20); while active, its remaining time (6 s, or 10 s with the upgrade), however many stacks it was activated with | With Momentum or while active |
| Ogryn | Heavy Hitter | Held stacks (8); the filled area turns red-orange from its end as the shared timer runs down | With stacks |
| Ogryn | Burst Limiter Override | Held damage stacks from ranged kills (10); the filled area turns red-orange from its end as the shared timer runs down | With stacks |
| Ogryn | Feel No Pain | Strength stacks (10) in whole steps; the next stack's share fills in light blue over the 2 s restore interval, regained stacks sweep in | Below the maximum, including 0 (or always) |
| Psyker | Warp Siphon | Held Warp Charges (4, or 6 with the upgrade); the next charge's share warns before it decays | With charges |
| Psyker | Disrupt Destiny | Held stacks (15, or 25 with the upgrade; 5 s or 10 s per stack); the next stack's share warns | With stacks |
| Psyker | Empowered Psionics | Stored empowered Blitz charges (1, or 3 with the upgrade) | With charges (optionally only with the Blitz in hand) |
| Arbitrator | Execution Order | The personal buff's remaining time; marks, the Cyber-Mastiff's buff and permanent stacks do not count | While the buff runs |
| Arbitrator | Terminus Warrant | The active melee or ranged effect's remaining time; otherwise the stacks stored for your next weapon switch | With an effect or stacks |
| Arbitrator | Forceful | Held stacks (10); the next stack's share warns before it decays | With stacks |
| Arbitrator | Lone Wolf | Outer ring: the time until your next automatic Blitz charge (45 s for grenades, 90 s for the Shock Mine) | While charges are missing |
| Arbitrator | Go Get 'Em!, Unleashed Brutality | Nothing: Cyber-Mastiff keystones with nothing to track | Never |
| Hive Scum | Vulture's Mark | Held stacks (3); the filled area turns red-orange from its end as the shared timer (8 s, or 12 s with the upgrade) runs down | With stacks |
| Hive Scum | Adrenaline Frenzy | Build-up stacks (30) before Frenzy; while Frenzy runs, its remaining time | With stacks or Frenzy |
| Hive Scum | Chemical Dependency | Held stacks (3 at 90 s each, or 4 at 60 s with the upgrade); the next stack's share warns | With stacks |
| Skitarius | Redline Capacitors | Held stacks (4, or 5 with the upgrade); the next stack's share warns before it decays | With stacks |
| Skitarius | Power Overload | Your charge toward the next overload (30); while the Power Overload buff is on you, its remaining time, also when an ally triggered it | With charge or the buff |
| Skitarius | Flensing Protocols | Strength stacks (6, or 8 with the upgrade) in whole steps; regained stacks sweep in | Below the maximum, including 0 (or always) |
| Sister Novitiate | Sainted Reliquae | The current mode as a full ring in its colour: Attack Mode after your Primary Act of Faith, Defence Mode after your Secondary Act of Faith, and Tranquility Mode with Battlefield Meditation; with Empowerment Through Repetition, an empowered mode counts down its 10 s; with Echoes of Faith, the mode you left lingers in its colour (10 s); by default fades out 2 s after a change and shows again with each Act of Faith | From your first mode |
| Sister Novitiate | God Emperor's Beacon | Held stacks (25) toward the activation; the filled area turns red-orange from its end as the shared timer (8 s) runs down; after the activation, the boost's remaining time (8 s) | With stacks or the boost |
| Sister Novitiate | Auto-Chastise | Held stacks from melee kills (12, or 20 with Catechism of Austerity and no more than one Act of Faith selected; 5 s each); the next stack's share warns before it decays | With stacks |
| Sister Novitiate | Miraculous Resilience | Outer ring: while the protection keeps you alive after a lethal hit, the Faith it drains (10 per second) until you are knocked down; red-orange below the near-expiry share | During the protection |

The numbers in brackets are the values of game version 1.14.0, for orientation; the mod reads them from the game.

* **Hybrid keystones show one thing at a time.** While the active buff runs, its countdown takes the ring, and resources you rebuild meanwhile stay hidden, also from the stack label. When it ends, the ring switches straight to the resource you hold now.
* **Weapons Specialist and Terminus Warrant** show the pool for your *next* switch: with your melee weapon out, the resources that the switch to ranged will use, and the other way round. With the Blitz or an item in hand, no pool is shown.
* **Weapons Specialist and Martyrdom** have the same `Visibility` setting, but default to `Always` and stay hidden at zero in both modes: `Always` shows them from the first stack up to the maximum, `Below maximum` hides them again a second after the maximum is reached. Weapons Specialist's active countdown is shown either way.
* **Feel No Pain, Flensing Protocols and Focus Target!** stay out of the way at their maximum and appear as soon as you lose a stack. At zero the ring stays visible, empty. Regained stacks sweep in over 0.3 s, and when the maximum returns the full ring stays visible for a second before it hides. Their `Visibility` setting can show them at the maximum too.
* **Refill of Feel No Pain and Focus Target!** Feel No Pain restores one stack 2 s after your last lost and your last restored stack, and keeps restarting that timer while you are knocked down; Focus Target! gains one stack 1.5 s after its last change, such as a gained stack or a tag that used your stacks. Your client is not sent these timers, so the mod rebuilds them from the losses and gains it sees, which arrive with the same delay as the new stack. The next stack's share fills in light blue over those 2 s, the remaining seconds label counts down to it, and the share turns purple when the stack actually arrives. Until the mod has seen a stack come or go, for example right after enabling it, no refill is shown.
* **Until Death** is hidden while it is ready. With `Show cooldown` off, it hides as soon as the protection ends.
* **Zealous Pilgrim**, the Until Death modifier, grants a shorter protection when you use your combat ability (with Shroudfield when its stealth ends, with Chorus when the channel ends). It is a separate buff that does not start Until Death's cooldown, so it shows as its own purple countdown, also while the cooldown runs, and the cooldown display continues afterwards. If both protections run at once, the ring shows the one with more time left.
* **Sainted Reliquae** has no timer of its own: your mode lasts until your next Act of Faith switches it. The ring therefore stays full in the mode's colour, which you can choose per mode under `Apply custom colors` (see [Colors](#colors)). Your Primary Act of Faith enters Attack Mode and your Secondary Act of Faith Defence Mode; with Battlefield Meditation, performing the same Act of Faith a second time enters Tranquility Mode. With Echoes of Faith, the effect of the mode you left lingers for 10 s: its colour then takes the start of the ring, half of it at first, and empties counter-clockwise back to 12 o'clock, and the remaining seconds label counts it down. With two lingering modes, the one with more time left is shown. With Empowerment Through Repetition, performing the same Act of Faith again empowers the mode for 10 s, and every further repeat restarts those 10 s: the ring then empties counter-clockwise in the mode's colour and turns red-orange below the `Near-expiry warning` share. The game keeps that timer on the server, so the mod restarts it at each of your own repeated Acts of Faith. When an empowered mode and a lingering mode both run, the one with more time left is shown.
  With `Fade out after activation` on (the default), the ring stays visible while a timer runs and for 2 s after a mode change or the end of a timer, then fades out over 1 s and hides until the next change. With `Flash on Act of Faith` on (the default), every Act of Faith shows the ring for 1 s and pulses it, also when you stay in the same mode, so a repeated Attack Act shows that you are still in Attack Mode. With fading off, the ring always stays visible and an Act of Faith only pulses it.
* **God Emperor's Beacon** shows its stacks building toward the activation, which needs all 25 stacks and an Act of Faith spending at least 15 Faith. Every Staggering Attack and every blocked attack refreshes their shared timer, also at 25 stacks; when it runs out, all stacks are lost at once. After the activation, the boost's countdown takes the ring, and stacks you build meanwhile stay hidden until it ends.
* **Miraculous Resilience** has no cooldown and no fixed duration: after it saved you, Faith drains by 10 per second, while regeneration, kills and spending also change it, until you are knocked down at zero. The outer ring is therefore filled by your Faith rather than a time, and turns red-orange below the `Near-expiry warning` share.

<details>
<summary>Buff templates (for modders)</summary>

A keystone counts as selected while its controller or passive buff is present, so talents disabled by a game mode and talent changes are followed as the game applies them. Your buffs are scanned once when you join a mission or respawn; after that the game's `event_player_buff_added` and `event_player_buff_removed` events, which the game's own buff bar listens to as well, keep the watched buffs current, so nothing is scanned per frame. The only hook is a read-only `hook_safe` on `PlayerUnitAbilityExtension.consume_ability_usage_cost`, which runs right after the game charges an ability's cost. The mod counts only your own uses and ignores those repeated while the game resimulates past frames. Only Sainted Reliquae reads the count: no buff or event shows a client its own Act of Faith that keeps the mode, and the empowered timer exists only on the server. Counts come from `visual_stack_count()`, which already handles talent resources, parent buffs, stack offsets and custom counts. Timers are `start_time() + duration()` against `FixedFrame.get_latest_fixed_time()`, the clock the buffs use; `duration()` includes extra duration a talent added to the instance. Sainted Reliquae's lingering markers have no duration of their own; they are timed from `start_time()` and the game's `TalentSettings.dauntless.keystones.spell_slinger.lingering_time`. Its empowered countdown runs `TalentSettings.dauntless.keystones.spell_slinger.empowered_time` from your last Act of Faith of the current mode's ability type (`combat_ability` for Attack, `grenade_ability` for Defence), if it came no more than 1 s before the empowered buff appeared, and otherwise from that buff's arrival. God Emperor's Beacon's shared timer is its controller's proc window, `active_start_time() + _active_duration()`. Faith comes from the ability extension's `remaining_ability_resource_percentage("combat_ability")`, which the game's own Faith bar reads.

| Keystone | Selected by | Read | Maximum |
| --- | --- | --- | --- |
| Marksman's Focus | `veteran_snipers_focus` | `veteran_snipers_focus_stat_buff`, `_increased_stacks` | `max_stacks()` |
| Focus Target! | `veteran_improved_tag` | same buff (`talent_resource.current_resource`) | `template_data().max_stacks` |
| Weapons Specialist | `veteran_weapon_switch_passive_buff` | active: `veteran_weapon_switch_ranged_buff`, `_melee_buff`; pool: `veteran_weapon_switch_ranged_visual` (melee wielded), `_melee_visual` (ranged wielded) | `max_stacks()` |
| Until Death | `zealot_resist_death` | same buff: `active_start_time()`, `_active_duration()`, `_cooldown_duration()`; Zealous Pilgrim's protection: `zealot_resist_death_temp` | - |
| Blazing Piety | `zealot_fanatic_rage` | active: `zealot_fanatic_rage_buff`; resource: same buff | `talent_resource.max_resource` |
| Martyrdom | `zealot_martyrdom_base` | same buff | `template_data().max_stacks` |
| Inexorable Judgement | `zealot_quickness_passive` | active: `zealot_quickness_active`, `_increased_duration`; resource: same buff | child template `max_stacks` |
| Heavy Hitter | `ogryn_passive_heavy_hitter` | `ogryn_heavy_hitter_damage_effect` | `max_stacks()` |
| Burst Limiter Override | `ogryn_blo_new_passive` | `ogryn_blo_stacking_buff` | `max_stacks()` |
| Feel No Pain | `ogryn_carapace_armor_parent` | same buff | child template `max_stacks` |
| Warp Siphon | `psyker_passive_souls_from_elite_kills` | `psyker_souls`, `_increased_max_stacks` | `max_stacks()` |
| Disrupt Destiny | `psyker_marked_enemies_passive` | `psyker_marked_enemies_passive_bonus_stacking`, `_increased_stacks`, `_increased_duration` | `max_stacks()` |
| Empowered Psionics | `psyker_empowered_grenades_passive`, `_improved` | `psyker_empowered_grenades_passive_visual_buff`, `_increased` | `template_data().max_stacks` |
| Execution Order | `adamant_execution_order` | `adamant_execution_order_buff` | - |
| Terminus Warrant | `adamant_terminus_warrant` | active: `adamant_terminus_warrant_melee_stat_buff`, `_ranged_stat_buff` (and `_improved`); pool: `adamant_terminus_warrant_ranged` (melee wielded), `_melee` (ranged wielded) | `max_stacks()` |
| Forceful | `adamant_forceful` | `adamant_forceful_stacks` | `max_stacks()` |
| Lone Wolf | `adamant_grenade_replenishment` | same buff: `template_data().next_grenade_t`, `.cooldown`; ability extension `missing_ability_charges("grenade_ability")` | - |
| Go Get 'Em!, Unleashed Brutality | `adamant_companion_focus_ranged`, `adamant_companion_focus_elite` | debug output only | - |
| Vulture's Mark | `broker_keystone_vultures_mark_on_kill` | `vultures_mark` | `max_stacks()` |
| Adrenaline Frenzy | `broker_keystone_adrenaline_junkie` | active: `broker_keystone_adrenaline_junkie_proc`; resource: `_stack` | `max_stacks()` |
| Chemical Dependency | `broker_keystone_chemical_dependency` | `broker_keystone_chemical_dependency_stack` | `max_stacks_cap()` |
| Redline Capacitors | `cryptic_redline` | `cryptic_redline_stack` | `max_stacks_cap()` |
| Power Overload | `cryptic_overload_keystone` | active: `cryptic_overload_keystone_allies_buff`; resource: `cryptic_overload_keystone_stack` | `max_stacks_cap()` |
| Flensing Protocols | `cryptic_dissector` | `cryptic_dissector_stack` | `max_stacks_cap()` |
| Sainted Reliquae | `dauntless_keystone_spell_slinger` | mode: `dauntless_keystone_spell_slinger_attack_mode_icon_dummy`, `_defense_mode_icon_dummy`, `_tranquility_mode_icon_dummy` (the newest counts); lingering: `…_attack_mode_lingering_display_dummy` and the same for the other modes; empowered: the current mode's `…_empower_increase`, timed from your Acts of Faith | - |
| God Emperor's Beacon | `dauntless_keystone_radiance` | active: `dauntless_keystone_radiance_boost_on_proc`; stacks: same buff, whose `visual_stack_count()` leaves out the stack buff's baseline; shared timer: same buff's proc window | template field `radiance_max_stacks` |
| Auto-Chastise | `dauntless_keystone_auto_chastise` | `dauntless_keystone_auto_chastise_stack` | `max_stacks_cap()` |
| Miraculous Resilience | `dauntless_passive_resist_death` | active: `dauntless_passive_resist_death_effect`; fill: Faith | - |

The mode icon markers are added only to your own buffs, never through coherency, so an ally's mode cannot show in your ring; the controller's `template_data` is not read, as most of it exists only on the server.

The renderer also supports a progressive style for stacks that expire one at a time, where the next stack's share drains instead of changing colour (`decay_style = "progressive"` in the registry). Every keystone above uses the stable style, so the style has no setting.

</details>

## Settings

`Ring` group:

| Setting | Default | Range / options |
| --- | --- | --- |
| Ring style | Segmented | `Segmented`: 48 square segments per ring. `Smooth`: continuous bands with softened edges and exact shares (see [Ring styles](#ring-styles)). Applies to both rings |
| Follow crosshair | On | Moves the rings with the crosshair as camera sway, weapon sway and recoil move it; the offsets then count from the crosshair. Off keeps the rings at the screen centre |
| Ring size | 40 | 12-150 px radius of the inner ring at 1080p |
| Ring thickness | 3 | 1-10 px at 1080p: the size of each inner ring segment, or the width of the smooth band |
| Outer ring gap | 5 | 1-30 px between the inner and the outer ring at 1080p |
| Outer ring thickness | 2 | 1-10 px at 1080p: the size of each outer ring segment, or the width of the smooth band |
| Horizontal offset | 0 | -960 to 960 px from the screen centre, or from the crosshair with `Follow crosshair` on |
| Vertical offset | 0 | -540 to 540 px from the screen centre, or from the crosshair with `Follow crosshair` on |
| Pulse | On | Briefly thickens a ring on activation, refresh, the switch to the cooldown and reaching the maximum stacks, and when a mode changes or becomes empowered or, with `Flash on Act of Faith`, on each Act of Faith |
| Pulse on every stack change | Off | With `Pulse` on, also pulses whenever a stack is gained or lost |
| Show stack count | Off | Number of held stacks, right of the rings |
| &nbsp;&nbsp;Horizontal offset, Vertical offset | 0, 0 | -200 to 200 px at 1080p from the stack count's default place; nested under `Show stack count` |
| Show remaining seconds | Off | Seconds of the ring's timer, left of the rings, with tenths below 10 s |
| &nbsp;&nbsp;Horizontal offset, Vertical offset | 0, 0 | -200 to 200 px at 1080p from the remaining seconds' default place; nested under `Show remaining seconds` |

`Appearance` group:

| Setting | Default | Range / options |
| --- | --- | --- |
| Active color | RGB `170, 90, 255`, alpha `235` (purple) | The filled part of a ring: stacks, resources, active effects. Sainted Reliquae uses its mode colours instead, and a ring with `Apply custom colors` on uses its own, as Miraculous Resilience does by default |
| Unfilled segment color | RGB `70, 82, 86`, alpha `80` (faint grey) | The part of a ring that is not filled |
| Expiring color | RGB `255, 90, 70`, alpha `235` (red-orange) | What an expiring stack turns toward, an active effect's last moments and Faith running low. A ring with `Apply custom colors` on uses its own, as Miraculous Resilience does by default |
| Cooldown color | RGB `110, 175, 235`, alpha `220` (light blue) | Until Death's cooldown, Lone Wolf's next Blitz charge and the stack being restored for Feel No Pain and Focus Target!. A ring with `Apply custom colors` on uses its own |
| Near-expiry warning | 25 % | 0-100 % of an active effect's duration at whose end the ring turns the expiring colour, and the share of Faith below which Miraculous Resilience's ring does; 0 turns it off. Cooldowns are not affected |

One group per class, with a checkbox for each keystone that draws a ring and for Miraculous Resilience, all on by default:

| Group | Keystones | Extra settings |
| --- | --- | --- |
| Veteran | Marksman's Focus, Focus Target!, Weapons Specialist | `Visibility` for Focus Target! (default Below maximum) and Weapons Specialist (default Always) |
| Zealot | Until Death, Blazing Piety, Martyrdom, Inexorable Judgement | `Show cooldown` (on) and `Ring position` (default Outer ring) for Until Death, `Visibility` (default Always) for Martyrdom |
| Ogryn | Heavy Hitter, Burst Limiter Override, Feel No Pain | `Visibility` (Below maximum / Always) for Feel No Pain |
| Psyker | Warp Siphon, Disrupt Destiny, Empowered Psionics | `Only show with Blitz selected` (off) for Empowered Psionics |
| Arbitrator | Execution Order, Terminus Warrant, Forceful, Lone Wolf | `Ring position` (default Outer ring) for Lone Wolf |
| Hive Scum | Vulture's Mark, Adrenaline Frenzy, Chemical Dependency | |
| Skitarius | Redline Capacitors, Power Overload, Flensing Protocols | `Visibility` (Below maximum / Always) for Flensing Protocols |
| Sister Novitiate | Sainted Reliquae, God Emperor's Beacon, Auto-Chastise, Miraculous Resilience | `Fade out after activation` (on) and `Flash on Act of Faith` (on) for Sainted Reliquae, `Ring position` (default Outer ring) for Miraculous Resilience |

Each of these checkboxes also holds `Apply custom colors`, off by default and on for Miraculous Resilience; see [Colors](#colors). The extra settings sit indented under the checkbox of the keystone they belong to, and are hidden while that keystone is switched off. The keystone and class names in these groups come from the game's own localization, so they match your talent tree in your game language.

`Miscellaneous` group:

| Setting | Default | Range / options |
| --- | --- | --- |
| Debug output | Off | Writes detected keystones and phase changes to the game's log file (see [Debug output](#debug-output)) |

Every setting applies immediately. Changing a keystone's settings only changes what is shown: tracking reads the game's state afresh every frame, so toggling a checkbox, the cooldown display or a visibility option never resets, pauses or consumes anything. The rings scale with your resolution like the game's own crosshair and ignore the HUD scale option. Disabling the mod through the standard mod toggle hides the rings and stops all tracking.

### Colors

Each colour has its own picker with an alpha channel, from 0 (invisible) to 255 (fully opaque). The expiring colour is reached gradually. For stacks that expire one at a time, the next stack's share moves from the active colour toward it in 32 steps over its timer, so it is fully red-orange just as that stack expires. For stacks with a shared timer, the filled area switches to it from its end at an even pace, segment by segment or, with the smooth style, continuously, so the whole filled area has turned just as the stacks expire. The near-expiry warning of a timed active effect switches to it in one step.

Every ring can also have colours of its own. Under each keystone's checkbox, and Miraculous Resilience's, `Apply custom colors` reveals the ring's own colours, only those that ring can show: an `Active color`; an `Expiring color` for rings with timed stacks or effects; and a `Cooldown color` for the four that show a cooldown, a countdown or a stack being restored (Until Death, Lone Wolf, Focus Target! and Feel No Pain). Lone Wolf, which only counts down, has just the `Cooldown color`. While it is on, the ring uses these instead of the general colours above; they start at the same defaults, Miraculous Resilience's fill excepted. For Sainted Reliquae it holds the three mode colours, `Attack Mode color` (orange-gold), `Defence Mode color` (cyan) and `Tranquility Mode color` (green), in place of the active colour, and its expiring colour; while it is off, the modes keep these default colours. Miraculous Resilience has it on by default, with its fill in Until Death's light blue (RGB `110, 175, 235`, alpha `220`), so it stands apart from the keystone ring next to it; switch it off to draw it in the general colours.

## Perfect Thrust

Perfect Keystones and Perfect Thrust are separate mods and can be enabled together without changes to either. Perfect Thrust's ring has a 32 px radius by default; Perfect Keystones' inner ring defaults to 40 px and its outer ring to about 48 px, so all rings fit around the crosshair without touching, also while they pulse. If you enlarge Perfect Thrust's ring, raise `Ring size` accordingly, or move one of them with the offsets.

Both mods' smooth styles work together. Perfect Thrust's smooth ring paints its filled arc through the game's drawing mask. All HUD elements share that mask, so a second masked ring around the crosshair would take Perfect Thrust's colour where the two overlap, and the other way round. Perfect Keystones' smooth rings therefore use no mask: they are drawn as triangles in exact colours, so neither mod tints the other's ring.

## UI Throttle

[UI Throttle](https://www.nexusmods.com/warhammer40kdarktide/mods/1386) saves CPU time by refreshing most HUD elements on a schedule, 30 times a second by default, instead of every frame. Perfect Keystones opts out of it, so with UI Throttle installed the rings still update every frame: countdowns run smoothly, stack changes show in the frame they happen, and the expiring colour and pulses come on time, the same as without UI Throttle. Nothing needs to be set up in either mod, and the rings do not need to go on UI Throttle's protected element list.

For modders: the HUD element sets UI Throttle's `_ui_throttle_exempt` flag when it is created; no UI Throttle function is hooked.

## Debug output

With `Debug output` enabled, the mod writes what it detects to the game's log file. The log files are in `%APPDATA%\Fatshark\Darktide\console_logs`; the lines are DMF info messages, `[MOD][PerfectKeystones][INFO] [Perfect Keystones] ...`:

```text
[Perfect Keystones] bound to a cryptic, watching 7 buff templates
[Perfect Keystones] redline_capacitors (cryptic_redline) selected
[Perfect Keystones] redline_capacitors: hidden -> held (1/4, timer 12.00/12.00s)
[Perfect Keystones] redline_capacitors: held -> hidden
[Perfect Keystones] power_overload: building -> active (8.00/8.00s)
```

A line is written when a keystone becomes selected or unselected and whenever its ring's phase changes: `active` (a timed effect, or Miraculous Resilience with its Faith in percent), `building` (a resource before an activation), `held` (stacks), `cooldown`, `replenishing` (Lone Wolf), `mode` (Sainted Reliquae's mode by number, 1 Attack, 2 Defence, 3 Tranquility; a line is also written when the mode changes or its empowerment starts or ends, and its empowered countdown shows as `active`) or `hidden` (also when Sainted Reliquae's ring fades out). Go Get 'Em! and Unleashed Brutality log `selected, no ring by design`.

## Limitations

* **Timers on a multiplayer client follow the server's messages.** Most keystone buffs are granted by the server; your client starts their timers when the message arrives, so in multiplayer a countdown can run up to one ping behind the server, and a stack can disappear a moment after the ring reached its warning colour. Refreshes the server sends correct the timer. In solo play there is no delay.
* **Lone Wolf follows your client's own replenishment timer.** The game runs this timer on your client too, from your client's charge count; it can differ slightly from the server's in multiplayer.
* **Starting stacks of Feel No Pain and Flensing Protocols** reach your client over the network when you spawn. A missing stack only shows half a second after the effect appears, so the ring does not flash while they arrive.
* **Terminus Warrant and Weapons Specialist show no pool** while the Blitz or an item is in hand, as the next switch is not known then.
* **Expired buffs vanish when the server says so.** A buff whose timer ran out on your client stays at an empty ring until the server removes it, usually within a ping.
* **Sainted Reliquae's empowered countdown is rebuilt from your Acts of Faith.** The game keeps the timer on the server and restarts it with each repeated Act of Faith; the mod does the same with the Acts it sees on your client, so in multiplayer the countdown can end up to one ping before the server removes the empowerment. An ally Sister Novitiate in coherency whose same mode is empowered gives you the same buff: without an Act of your own, the countdown then starts when the buff arrives and does not follow her repeats, so it can end before her empowerment does. A lingering mode is timed from the moment your client learns of it.
* **God Emperor's Beacon stacks reach a multiplayer client with your ping.** The server decides them, as staggers are only known there, so a stack appears a moment after the staggering hit or block. Auto-Chastise stacks, in contrast, are predicted by your client at the melee kill; one the server does not confirm disappears again.
* **Miraculous Resilience shows Faith, not time.** How long the protection lasts depends on your Faith regeneration, kills and spending while it runs.
* **The game's Faith arc around the crosshair.** The Sister Novitiate's optional crosshair Faith bar (off by default) sits about 145 px left of the crosshair at 100 % HUD scale and moves inward with a smaller HUD scale, which the rings ignore. Only at the smallest HUD scales, about 55 % and below, can it reach the remaining-seconds label's digits; move the label with its offsets if they meet.
* **Smooth edges are softened, not shader-smoothed.** Perfect Thrust's smooth arc gets its fully smooth edges from the game's drawing mask, which Perfect Keystones leaves to it (see [Perfect Thrust](#perfect-thrust)). The edge strips halve the stair-stepping of plain triangles, as measured in game; the ends of an arc and the borders between colours are straight cuts.
* **No Custom HUD integration.** Position the rings with the offset settings.
* The mod reads a few internal fields of the game's buffs and hooks one game function. A game update that renames a buff field hides the affected ring, or only a detail of it, until the mod is updated. If it renames the hooked function, DMF reports an error and skips the hook, and Sainted Reliquae no longer sees your Acts of Faith: its empowered countdown then starts when the buff arrives and is not restarted by repeated Acts, so it can end early, and an Act that keeps the mode without newly empowering it no longer shows the ring. Neither affects gameplay.

## Credits & Sources

Keystone names and values follow the game's talent definitions and the excellent guides by [kuli](https://steamcommunity.com/id/kulii):

* [\[1.14.x\] Veteran Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3094038976)
* [\[1.14.x\] Zealot Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3088553235)
* [\[1.14.x\] Ogryn Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3094034467)
* [\[1.14.x\] Psyker Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3094028505)
* [\[1.14.x\] Arbitrator Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3472722314)
* [\[1.14.x\] Hive Scum Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3586590987)
* [\[1.14.x\] Skitarius Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3674757853)
* [\[1.14.x\] Sister Novitiate Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3822266664)

Game mechanics were checked against [Aussiemon's Darktide source code](https://github.com/Aussiemon/Darktide-Source-Code) for version 1.13.2, and against the game's decompiled source for versions 1.14.0 and 1.14.1. The ring rendering comes from [Perfect Thrust](https://github.com/LucLeto/darktide-mods-perfect-thrust).
