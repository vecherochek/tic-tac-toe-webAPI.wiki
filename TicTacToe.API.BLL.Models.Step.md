#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.BLL.Models](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.BLL.Models)

## Step Class

Class describing the step

```csharp
public class Step
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Step
### Properties

<a name='TicTacToe.API.BLL.Models.Step.Cell'></a>

## Step.Cell Property

Cell

```csharp
public TicTacToe.API.BLL.Models.Cell Cell { get; set; }
```

#### Property Value
[Cell](TicTacToe.API.BLL.Models.Cell.md 'TicTacToe.API.BLL.Models.Cell')

<a name='TicTacToe.API.BLL.Models.Step.OwnerId'></a>

## Step.OwnerId Property

Id of the player who made the move

```csharp
public System.Guid OwnerId { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.BLL.Models.Step.Type'></a>

## Step.Type Property

Figure type

```csharp
public TicTacToe.API.BLL.Enums.FigureType Type { get; set; }
```

#### Property Value
[FigureType](TicTacToe.API.BLL.Enums.FigureType.md 'TicTacToe.API.BLL.Enums.FigureType')