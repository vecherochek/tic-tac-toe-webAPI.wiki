#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Responses](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Responses)

## AuthResponse Class

Auth Response

```csharp
public class AuthResponse :
System.IEquatable<TicTacToe.API.Responses.AuthResponse>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AuthResponse

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[AuthResponse](TicTacToe.API.Responses.AuthResponse.md 'TicTacToe.API.Responses.AuthResponse')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Responses.AuthResponse.AuthResponse(TicTacToe.API.BLL.Models.Player)'></a>

## AuthResponse(Player) Constructor

Auth Response

```csharp
public AuthResponse(TicTacToe.API.BLL.Models.Player Player);
```
#### Parameters

<a name='TicTacToe.API.Responses.AuthResponse.AuthResponse(TicTacToe.API.BLL.Models.Player).Player'></a>

`Player` [Player](TicTacToe.API.BLL.Models.Player.md 'TicTacToe.API.BLL.Models.Player')

Information about player
### Properties

<a name='TicTacToe.API.Responses.AuthResponse.Player'></a>

## AuthResponse.Player Property

Information about player

```csharp
public TicTacToe.API.BLL.Models.Player Player { get; set; }
```

#### Property Value
[Player](TicTacToe.API.BLL.Models.Player.md 'TicTacToe.API.BLL.Models.Player')