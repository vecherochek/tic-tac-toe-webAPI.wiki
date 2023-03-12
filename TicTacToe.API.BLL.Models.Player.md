#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.BLL.Models](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.BLL.Models)

## Player Class

Класс, описывающий игрока

```csharp
public class Player
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Player
### Properties

<a name='TicTacToe.API.BLL.Models.Player.Id'></a>

## Player.Id Property

Id игрока

```csharp
public System.Guid Id { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.BLL.Models.Player.IsOnline'></a>

## Player.IsOnline Property

Текущий онлайн игрока

```csharp
public bool IsOnline { get; set; }
```

#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

<a name='TicTacToe.API.BLL.Models.Player.Nickname'></a>

## Player.Nickname Property

Nickname игрока (уникальный)

```csharp
public string Nickname { get; set; }
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='TicTacToe.API.BLL.Models.Player.SaltedPassword'></a>

## Player.SaltedPassword Property

Пороль от аккаунта

```csharp
public byte[] SaltedPassword { get; set; }
```

#### Property Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')