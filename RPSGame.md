# RPSGame class

Represets Rock, Paper, Scissors game instance.

```csharp
public class RPSGame
```

## Properties

### Score

Returns current game Score. See [Score](./Score.md) class for more information.

```cs
public Score Score { get; }
```

### Rounds

Returns list of all rounds. See [Round](./Round.md) for more information.

```cs
public List<Round> Rounds { get; }
```

### CurrentRound

Returns current round. See [Round](./Round.md) for more information.

```cs
public Round CurrentRound { get; }
```

### IsGameOver

Returns information about current game status. Game is over, when on player get **3 points**.

```cs
public bool IsGameOver { get;}
```

### Winner

Returns winner of current game. If game is still in progress, then returns `null`. See [Player](./Player.md) enum for information.

```cs
public Player Winner.
```

## Methods

### GetComputerPick

Generate computer pick based on [algoritm](./AI_Algoritm.md). Also see [Pick](./Pick.md) enum for more information.

```cs
public Pick GetComputerPick(Pick playerPick)
```

#### Paramters

*`playerPick`* [`Pick`](./Pick.md)

Input player pick.

#### Returns

[`Pick`](./Pick.md)

Pick choosen by computer based on [algoritm](./AI_Algoritm.md).