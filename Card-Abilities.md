# Card Abilities And Targeting (In migration)

### The basics of a Card Ability, be it either an Active Ability or a Spell Ability:

## Current:
* Owner -> Player Manager of who owns the Ability.
* Origin -> Card object that is using the Ability.
* Activate(ID id, Card card) -> Activates ability with target ID and Card. In case of an ability that doesn't allow target selection, passthrough origin id and card.
* NeedsTarget() -> Indicates if the ability requires the player to select a target.
* SelectRandomTarget(List<(ID, Card)> possibleTargets) -> Gets a random target from all viable targets for Ai use.
* IsCardValid(ID id, Card card) -> Ability check to confirm if card is a valid target for ability.
* GetPossibleTargets(PlayerManager enemy) -> Sets up list of all viable targets in play.
* GetPriority() -> Get priority for ability to calculate best target.


## Planned New:

* Activate(ID id, Card card) -> Delegate sent via EventBus to target card(s).
* NeedsTarget() -> Indicates if the ability requires the player to select a target.
* IsCardValid(ID id, Card card) -> Delegate sent via EventBus to all possible targets, used as a check to add to global list and enable Target UI.
* GetTargetType() -> returns target type for AI Targeting
