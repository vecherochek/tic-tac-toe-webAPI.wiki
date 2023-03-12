#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.BLL.Models](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.BLL.Models)

## Game Class

Класс, содержащий информацию о игре

```csharp
public class Game
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Game
### Properties

<a name='TicTacToe.API.BLL.Models.Game.Id'></a>

## Game.Id Property

Id игры

```csharp
public System.Guid Id { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.BLL.Models.Game.IsFinished'></a>

## Game.IsFinished Property

Текущее состояние игры: закончена или продолжается

```csharp
public bool IsFinished { get; set; }
```

#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

<a name='TicTacToe.API.BLL.Models.Game.PlayerOId'></a>

## Game.PlayerOId Property

Id игрока, играющего за O

```csharp
public System.Guid PlayerOId { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.BLL.Models.Game.PlayerXId'></a>

## Game.PlayerXId Property

Id игрока, играющего за X

```csharp
public System.Guid PlayerXId { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.BLL.Models.Game.Steps'></a>

## Game.Steps Property

Список шагов, сделанных за игру. В бд хранится в формате Json

```csharp
public System.Collections.Generic.List<TicTacToe.API.BLL.Models.Step>? Steps { get; set; }
```

#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Step](TicTacToe.API.BLL.Models.Step.md 'TicTacToe.API.BLL.Models.Step')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')

<a name='TicTacToe.API.BLL.Models.Game.WinnerId'></a>

## Game.WinnerId Property

Id игрока, победившего в игре. Если ничья, то Id нулевой

```csharp
public System.Nullable<System.Guid> WinnerId { get; set; }
```

#### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')