#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Requests](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Requests)

## AddPlayerToRoomRequest Class

Add Player To Room Request

```csharp
public class AddPlayerToRoomRequest :
System.IEquatable<TicTacToe.API.Requests.AddPlayerToRoomRequest>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AddPlayerToRoomRequest

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[AddPlayerToRoomRequest](TicTacToe.API.Requests.AddPlayerToRoomRequest.md 'TicTacToe.API.Requests.AddPlayerToRoomRequest')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Requests.AddPlayerToRoomRequest.AddPlayerToRoomRequest(System.Guid)'></a>

## AddPlayerToRoomRequest(Guid) Constructor

Add Player To Room Request

```csharp
public AddPlayerToRoomRequest(System.Guid playerId);
```
#### Parameters

<a name='TicTacToe.API.Requests.AddPlayerToRoomRequest.AddPlayerToRoomRequest(System.Guid).playerId'></a>

`playerId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Player Id
### Properties

<a name='TicTacToe.API.Requests.AddPlayerToRoomRequest.playerId'></a>

## AddPlayerToRoomRequest.playerId Property

Player Id

```csharp
public System.Guid playerId { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')