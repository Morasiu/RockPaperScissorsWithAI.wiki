# Round

Represnts one round.

```cs
public class Round
```

## Properties

### HumanPick

Represents human pick. See [Pick](Pick) enum for more information.

```cs
public Pick HumanPick { get; set; }
```

### ComputerPick

Represents computer pick. See [Pick](Pick) enum for more information.

```cs
public Pick ComputerPick { get; set; }
```

### Winner

Represents winner of this round. See [Player](Player) for more information.

```cs
public Player Winner { get; }
```