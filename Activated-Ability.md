# Activated Ability

This is an abstract class that will dictate the necessary behaviours needed for any Activated Ability, for Creatures, Artifacts and Spells.

```csharp
public abstract class ActivatedAbility
{
    public abstract bool NeedsTarget();
    public abstract bool IsCardValid(ID id, Card card);
    public abstract void Activate(ID targetId, Card targetCard);    
}
```

## NeedsSelectTarget()

Returns a bool that indicated where the player needs to select a target for the ability. 

## Activate(ID id, Card card)

This method will contain all necessary logic for the ability effect.

## IsValidTarget(ID id, Card card)

This method will contain all necessary logic to check for whether a card is a valid target for the specified ability.
This is used for abilities with single and multiple targets
