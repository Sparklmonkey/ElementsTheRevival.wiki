# Ability Factory

A Factory that will return an object of type ActivatedAbility ### TODO Add page detailing composition of the base class

## GetAbilityForSkill(string skill)

Returns the ActivatedAbility object based on skill that is provided

## GetBestTarget(AiTargetType aiTargetType)

Returns a Tuple of (ID id, Card card) which will be the best target depending on the logic of the provided AiTargetType
This method will calculate each viable target score based on the original logic of Elements The Game (or as close as possible) and return the target with the highest score.

### CalculateXXXXXScore()

This method returns an int which will be used as the Score for a specific target. Parameters will depend on the needs of the calculation, available properties can be seen here: ### TODO Add page that details AiTargetType