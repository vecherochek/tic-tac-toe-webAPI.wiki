#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.BLL.Models](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.BLL.Models)

## PlayerScore Class

Класс, описывающий счет игрока

```csharp
public class PlayerScore
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PlayerScore
### Properties

<a name='TicTacToe.API.BLL.Models.PlayerScore.Draw'></a>

## PlayerScore.Draw Property

Количество проигрышей

```csharp
public int Draw { get; set; }
```

#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

<a name='TicTacToe.API.BLL.Models.PlayerScore.Games'></a>

## PlayerScore.Games Property

Общее количество игр

```csharp
public int Games { get; }
```

#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

<a name='TicTacToe.API.BLL.Models.PlayerScore.Lose'></a>

## PlayerScore.Lose Property

Количество игр, сыгранных вничью

```csharp
public int Lose { get; set; }
```

#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

<a name='TicTacToe.API.BLL.Models.PlayerScore.Wins'></a>

## PlayerScore.Wins Property

Количество побед

```csharp
public int Wins { get; set; }
```

#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')