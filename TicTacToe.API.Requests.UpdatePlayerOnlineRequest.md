#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Requests](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Requests)

## UpdatePlayerOnlineRequest Class

Update Player Online Request

```csharp
public class UpdatePlayerOnlineRequest :
System.IEquatable<TicTacToe.API.Requests.UpdatePlayerOnlineRequest>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; UpdatePlayerOnlineRequest

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[UpdatePlayerOnlineRequest](TicTacToe.API.Requests.UpdatePlayerOnlineRequest.md 'TicTacToe.API.Requests.UpdatePlayerOnlineRequest')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Requests.UpdatePlayerOnlineRequest.UpdatePlayerOnlineRequest(bool)'></a>

## UpdatePlayerOnlineRequest(bool) Constructor

Update Player Online Request

```csharp
public UpdatePlayerOnlineRequest(bool IsOnline);
```
#### Parameters

<a name='TicTacToe.API.Requests.UpdatePlayerOnlineRequest.UpdatePlayerOnlineRequest(bool).IsOnline'></a>

`IsOnline` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Information about the online player: true or false
### Properties

<a name='TicTacToe.API.Requests.UpdatePlayerOnlineRequest.IsOnline'></a>

## UpdatePlayerOnlineRequest.IsOnline Property

Information about the online player: true or false

```csharp
public bool IsOnline { get; set; }
```

#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')