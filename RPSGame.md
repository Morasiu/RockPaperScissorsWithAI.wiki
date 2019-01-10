# RPSGame class

Represets Rock, Paper, Scissors game instance.

```csharp
public class RPSGame
```

## Properties

### Score

Returns current game Score. See [Score](Score) class for more information.

```cs
public Score Score { get; }
```

### Rounds

Returns list of all rounds. See [Round](Round) for more information.

```cs
public IReadOnlyList<Round> Rounds { get; }
```

### CurrentRound

Returns current round. See [Round](Round) for more information.

```cs
public Round CurrentRound { get; }
```

### IsGameOver

Returns information about current game status. Game is over, when on player get **3 points**.

```cs
public bool IsGameOver { get;}
```

### Winner

Returns winner of current game. If game is still in progress, then returns `null`. See [Player](Player) enum for information.

```cs
public Player Winner.
```

## Methods

### GetComputerPick

Generate computer pick based on [algorithm](AI_Algorithm). Also see [Pick](Pick) enum for more information.

```cs
public Pick GetComputerPick(Pick playerPick)
```

#### Paramters

*`playerPick`* [`Pick`](Pick)

Input player pick.

#### Returns

[`Pick`](Pick)

Pick choosen by computer based on [algorithm](AI_Algorithm).