#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Requests](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Requests)

## CreateRoomRequest Class

Create Room Request

```csharp
public class CreateRoomRequest :
System.IEquatable<TicTacToe.API.Requests.CreateRoomRequest>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CreateRoomRequest

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[CreateRoomRequest](TicTacToe.API.Requests.CreateRoomRequest.md 'TicTacToe.API.Requests.CreateRoomRequest')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Requests.CreateRoomRequest.CreateRoomRequest(System.Guid)'></a>

## CreateRoomRequest(Guid) Constructor

Create Room Request

```csharp
public CreateRoomRequest(System.Guid playerId);
```
#### Parameters

<a name='TicTacToe.API.Requests.CreateRoomRequest.CreateRoomRequest(System.Guid).playerId'></a>

`playerId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Player Id
### Properties

<a name='TicTacToe.API.Requests.CreateRoomRequest.playerId'></a>

## CreateRoomRequest.playerId Property

Player Id

```csharp
public System.Guid playerId { get; set; }
```

#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')