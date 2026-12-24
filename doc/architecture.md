# xagna architecture

The script layer for the xAGNA NPC animation overhaul. It adds the mod's motions to the game additively and replaces no vanilla file.

![stack](img/xagna-architecture.png)

## Statistics

The pack re-animates 2087 motions and adds 14 new action motions and 2 new cover motions.

## Files

`xagna_core.script` holds the data: the kept animation entries, the PDA-draw variant specs, the standing-posture deltas, and the added states.
This is the file Chemzs edits to change motions. It carries no logic beyond returning those tables.
`xagna_mcm.script` registers the Behavior and Logging controls and exposes the settings to the rest of the mod. It also logs them at INFO on load.
The Behavior controls are the hello, approach-PDA, commander-PDA, and idle-PDA chances, and the wounded stand-up toggle.
`xagna_log.script` is the leveled logger and the animation sampler, writing to `xagna.log` and `xagna_animations.log`.
`zzz_xagna_overrides.script` applies the data at `on_game_start` and runs last so its edits win.

## Mechanism

The layer ships none of the table overrides, so vanilla `state_lib`, `state_mgr_animation_list` and `state_mgr_scenario` load whole, and the mod writes its entries into the live tables.
A kept animation entry or an added state replaces the one of that name whole. A posture edit changes only the fields it names.
Shipping no file override means it coexists with other NPC animation mods at the file level and survives a base-game update.
An entry the mod keeps replaces an earlier mod's edit of the same name, because `zzz_xagna_overrides.script` runs last.

A standing calm NPC near the actor draws a PDA on the idle scheme's roll, skipping a zombie, the decoy visual, and a companion.
The draw starts only from a neutral stance, such as idle, guard or a halted patrol, because the looping idle of any other state holds the animation layer and the PDA would never show.
It also waits for the animation layer to settle, with no put-on or put-away in flight, and then orders the PDA with a fast set, which ends the idle clip at once.
The 6 s hold starts once the PDA is out, since the npc straps his weapon and plays the put-on first, and a draw whose PDA is not out within 12 s ends.
While a draw is active, every scheme action waits on it, as in every vanilla plug, and an enemy or danger ends it at once.
A draw no action has started within 10 s is released, and a draw ends at once when another system orders the stalker a new state. The camper action takes no common precondition, so a wrap of `xr_camper.add_to_binder` adds the same wait to it.
A stalker whose weapon in hand cannot be strapped, such as a pistol, is skipped, because the strapped PDA state could not hide it.
The PDA in hand is `device_pda`, an animation prop with no trade value that the next draw creates again (`items_anim.ltx`), not a player PDA.
Chemzs's hand position is set for that prop: a swap to `pda_for_nps` puts the PDA wrong in the hand.
A commander you walk up to greets you with a beckon and may then draw a PDA, each on its own independent roll, so the two never fire as one fixed pair.
A recovering wounded NPC plays a get-up animation.
Every chance is an MCM slider, and 0 disables that behavior.

An into-sequence plays whole on state entry, so the approach PDA cannot be gated in the animation table.
`zzz_xagna_overrides.script` keeps `talk_default` and `choose` vanilla and builds PDA-carrying variant states from the live vanilla entries.
A wrap of `state_mgr.set_state` rolls once per approach and redirects the NPC to the matching variant.

The mod sets `npc_relaxed_idle_mode` to 0, the vanilla pose, on an exe that carries the cvar, and probes for it so an older exe is left alone.

## OMF assets

The mod carries the actor OMF set.
`stalker_animation_new.omf` is a byte-identical copy of `stalker_animation.omf`, kept as a motion-reference alias.
Models whose `.ogf` motion_refs point at the `stalker_animation_new` name load their animations through it, so dropping it leaves those models without motions.
Chemzs reports custom NPC models and modpacks depend on it.
A search of the installed loose `.ogf` found no dependent.
That search did not cover models inside packed modpack archives or packs not installed here.
It stays despite the duplication.
