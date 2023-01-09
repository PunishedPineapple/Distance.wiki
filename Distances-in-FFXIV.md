# General Information
FFXIV measures distances in yalms (y), which is the basic unit of the game's internal coordinate system.  By default, this plugin measures distances from the player's center to the ring of the target in two dimensions (height is ignored).

# Skill Range and Radius
The game uses a few different metrics when determining the distances at which skills can be used and hit entities, so please consider the following when taking or using distance measurements:

## Player to Enemy/Ally
**tl;dr:** With default plugin settings, you will be able to hit enemies with single-target skills 0.5y further away than your tooltips say, and will have to be 0.5y closer than your tooltips say to AoE heal or buff a party member.

- For all **targeted** skills, the skill's range is from the **edge** of the character's hitring (0.5y from character center) to the **edge** of the enemy's/ally's hitring.  This means that, for example, max melee range from an enemy's hitring is actually 3.5y as measured by this plugin, not the 3y stated on the tooltip.  The reason that distances reported by the plugin do not automatically take this into account is because it would then incorrectly report distances in terms of AoE skills.

- For **AoE** skills that have a radius, the radius is measured from the **center** of the target.  The target can be yourself (skills like Standard Step, Medica, etc.), an enemy (Flare, Akh Morn, etc.), or another player (Cure III).  For an AoE skill to hit an enemy, the **edge** of their hitring must be within the specific skill's radius of the skill target's center.  This is the distance that the plugin measures by default (player center to target hitring).

- For a **beneficial AoE** skill to hit another player, their **center** must be within the specific skill's radius of the target's center.  This means that, for example, a party member must be within 14.5y as measured by this plugin to be hit by medica, not the 15y stated on the tooltip.

- Accordingly, depending on your usage of the plugin, you may or may not wish to apply an offset to measured distances in the plugin settings; however, remember that offsetting to make targeted skill ranges match tooltips will make AoE radius off by another half yalm, and vise versa if offsetting for AoE healing skills.  This can also be partially alleviated by creating multiple widgets with different object type filters and ring settings.

## Enemy to Player
- For AoE attacks with a specific radius, the player's **center** must be within the radius of the attack (the well known, "your hitbox is a pixel").
- Targeted attacks have not been thoroughly tested, but are most likely from edge of enemy hitring to edge of player hitring.


## PvP
- This remains untested, but is most likely calculated in the same way as player to ally ranges/radii.


# Miscellaneous
The player's hitring appears to always be 0.5y for the purposes of distance measurement.  It may vary in size when mounted or transformed, but a fixed 0.5y radius appears to be used for all range calculations.  The one pseudo-exception to this seems to be when interacting with gathering nodes while mounted, in which case you can interact an additional 0.5y away than when unmounted.

Melee auto attacks appear to have a range of 3.1y.

In rare cases, some enemies appear to have hitrings that are different for targeted and AoE attacks.  The only one I know of for sure is the level 50 Striking Dummy (BNpc ID 541).  In this case, targeted skills use the visible ring, but AoE skills and auto attacks are computed using a ring of 0.5y.  This has not been tested in depth.

