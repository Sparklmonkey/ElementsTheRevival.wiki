# Activated Ability

This is an abstract class that will dictate the necessary behaviours needed for any Activated Ability, for Creatures, Artifacts and Spells.


## NeedsSelectTarget()

Returns a bool that indicated where the player needs to select a target for the ability

## GetAiTargetType(string skill)

Returns an object called AiTargetType that will provide all needed values for allowing the Ai to best select a target for an ability,

## GetActivateAbility()

Return a method with the same signature as the ActivateAbilityDelegate => void ActivateAbility(ID id, Card card)
This method will contain all necessary logic for the ability effect.

## IsValidTarget(ID id, Card card)

Return a method with the same signature as the IsValidTargetDelegate => bool IsValidTarget(ID id, Card card)
This method will contain all necessary logic to check for whether a card is a valid target for the specified spell.
