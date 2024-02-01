# Ai Scriptable Object

```csharp
public class EnemyAi : ScriptableObject
{
    public string opponentName; // Name of the Ai
    public int maxHp;           // Starting HP
    public Element mark;        // Mark element
    public string deck;         // Deck code
    public int spins;           // Spins earned when defeated
    public int coinAvg;         // Coins won when defeated, a random value is select ±2 of coinAvg
    public int costToPlay;      // How much electrum is needed to start battle

    public int scoreWin;        // How many points are earned when defeated
    public int hpDivide;        // Another property that is used to calculate score

    public string drawComponent;// Abstract class that dictates how the Ai draws cards. Ex. 2 card if hand count is less than 6.
}
```