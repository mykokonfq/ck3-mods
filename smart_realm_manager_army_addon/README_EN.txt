Smart Realm Manager — Army Addon 3.2.0
Target: locally installed CK3 1.20.1.2 (Crozier), 1.20.* family.
Build date: November 14, 2026. Game runtime testing is left to the user.

QUICK START
Enable the standalone mod. Decisions > Automated Armies > ENABLE.
Select SIEGE SUPPORT to allow the additional siege policy. NATIVE removes
that policy while retaining engine automation. DISABLE in this panel clears
both automation and siege support. No other Smart Realm Manager mod is needed.

CHANGES
Updated descriptors and checked GUI commands against the installed 1.20.1.2.
Native strategy is now the default. Siege support requires explicit selection.
In addition to the entire side's 2:1 strength, the player's own current military
strength must be at least 1.5 times the entire enemy side. Requires 60 war days,
score >=10 and <100, one war, a landed player leader, no debt and an unoccupied
capital. Great Holy Wars and wars involving other human players are excluded.
Restores native home/war-goal interception weight, reduces broad siege weights,
and removes enemy allies' holdings from the first objective group.
Historical stance identifiers are retained as unselectable records.
The panel shows automation, commander and raising settings and whether siege
conditions are met. Eligibility is not proof the engine selected the stance.

LIMITS
CK3 controls army movement, splitting, supply, combat and retreats. Stances only
weight objectives for a WAR SIDE, including its allied AI. This is not a direct
stack-order system, a local strength estimate or a guarantee of victory.
Conditions and policy changes take effect at the coordinator's next refresh.
Current strength values do not tell the mod where those troops actually are.
No combat modifiers, free troops or currency effects are added.

No script trigger for Companion AI state was confirmed in the installed API.
Disabling automation with the native button outside this panel DOES NOT clear
the optional siege policy. The panel warns about this. Press DISABLE or NATIVE
here to clear it. This panel's DISABLE always clears the policy; when automation
is already off, it does not toggle it back on.
Policy is character-scoped; check it again after succession or changing player.
Military settings remain under the user's control. Open Military from the panel,
then use its automation settings button; apply changes in the native dialog.

VALIDATION
Offline structure/reference/encoding checks and 21 policy scenarios evaluated
through both war and panel scopes. No game launch, CK3 parser, UI rendering or
army behavior test has been performed. Actual behavioral improvement is unproven.
Test a separate save with only this mod, compare NATIVE and SIEGE SUPPORT, then
check loss of eligibility, disabling and succession. Keep error.log, game.log,
gui_warnings.log and a save before any observed behavior problem.
Old mod stance IDs do not guarantee a 1.19 campaign is compatible with CK3 1.20.

INSTALL / ROLLBACK
Extract the mod directory and adjacent .mod file into the CK3 user mod folder,
then add the mod to a launcher playset. Never enable two copies simultaneously.
The release .mod uses a relative path. The installed descriptor uses an absolute
path. The project folder CK3-Army-Addon-1.20 contains the previous version,
launcher/config backups, build script, validator, manifest and install report.
Disable the new playset to stop loading the mod. Restoring launcher databases
is unnecessary for normal disabling and would discard later launcher changes.
