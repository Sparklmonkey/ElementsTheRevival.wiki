# Card Scriptable Object
Currently the cards are handled by a JSON file with all cards in json format. They are serialized on runtime. I used to have them as Scriptable objects, and I would like to have them as Scriptable objects again. This will make modifying them or even adding new cards easier.

### Current C# and Json Objects:
```csharp
public class Card
{
    public string iD;
    public string imageID;
    public string cardName;
    public CardType cardType;
    public int atk;
    public int def;
    public string skill;
    public int skillCost;
    public Element skillElement;
    public int cost;
    public Element costElement;
    public int rarity;
    public string desc;
    public PassiveSkills passiveSkills; // This is a struct that manages modifiers/abilities that can be affected by Lobotomize
    public InnateSkills innateSkills; // This is a struct that manages modifiers/abilities that are bit affected by Lobotomize

    public bool IsAflatoxin { get; set; }
    public bool AbilityUsed { get; set; }
    public bool ReadyUsed { get; set; }
    public int Poison { get; set; }
    public int Charge { get; set; }
    public int Freeze { get; set; }
    public int TurnsInPlay { get; set; }
    public int DefNow => def + DefModify - DefDamage;
    public int AtkNow => atk + AtkModify;
    public int DefModify { get; set; }
    public int DefDamage { get; set; }
    public int AtkModify { get; set; }
    public int BuyPrice => iD.IsUpgraded() ? iD.GetRegularBuyPrice() + 1500 : rarity * rarity * 6 + cost;
    public int SellPrice => rarity * rarity * 4 + cost;
}
``` 

```json
{
    "iD": "4sa",
    "imageID": "0",
    "cardName": "Quantum Pillar",
    "cardType": 0,
    "atk": 0,
    "def": 0,
    "skill": "",
    "skillCost": 0,
    "skillElement": 12,
    "cost": 0,
    "costElement": 12,
    "rarity": 1,
    "passiveSkills": {},
    "innateSkills": {},
    "desc": "Each turn 3 random quantums are generated"
}
```

### Proposed Scriptable Object

```csharp
public class Card : ScriptableObject
{
    public string cardId;
    public string cardName;
    public Sprite image;
    public CardType cardType;
    public int atk;
    public int def;
    public string skill;
    public int skillCost;
    public Element skillElement;
    public int cost;
    public Element costElement;
    public int rarity;
    public string desc;
    public PassiveSkills passiveSkills; // This is a struct that manages modifiers/abilities that can be affected by Lobotomize
    public InnateSkills innateSkills; // This is a struct that manages modifiers/abilities that are bit affected by Lobotomize
    public Counters counters; // This will be a struct to manage counters such as Poison/Freeze/Delay

    public bool AbilityUsed { get; set; }
    public int TurnsInPlay { get; set; }
    public int DefNow => def + DefModify;
    public int AtkNow => atk + AtkModify;
    public int DefModify { get; set; }
    public int AtkModify { get; set; }
    public int BuyPrice => iD.IsUpgraded() ? iD.GetRegularBuyPrice() + 1500 : rarity * rarity * 6 + cost;
    public int SellPrice => rarity * rarity * 4 + cost;
}
```
Note: I am aware there is not much difference except for the addition "Counters". But the idea is to have it as a scriptable object so that it will be easier to modify each card, or even add new cards.
I also plan on using Odin Inspector to make it a bit prettier to manage