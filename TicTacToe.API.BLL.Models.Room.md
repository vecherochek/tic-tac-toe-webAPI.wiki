#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.BLL.Models](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.BLL.Models)

## Room Class

Class describing the room

```csharp
public class Room
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Room
### Fields

<a name='TicTacToe.API.BLL.Models.Room.RoomPlayers'></a>

## Room.RoomPlayers Field

Room Players. Stored as json in the database

```csharp
public RoomPlayers RoomPlayers;
```

#### Field Value
[RoomPlayers](TicTacToe.API.BLL.Models.RoomPlayers.md 'TicTacToe.API.BLL.Models.RoomPlayers')
### Properties

<a name='TicTacToe.API.BLL.Models.Room.Games'></a>

## Room.Games Property

Room Games

```csharp
public System.Collections.Generic.List<TicTacToe.API.BLL.Models.Game> Games { get; set; }
```

#### Property Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Game](TicTacToe.API.BLL.Models.Game.md 'TicTacToe.API.BLL.Models.Game')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')

<a name='TicTacToe.API.BLL.Models.Room.Id'></a>

## Room.Id Property

Room Id

```csharp
public System.Guid Id { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')