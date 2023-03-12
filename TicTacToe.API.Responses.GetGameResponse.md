#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Responses](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Responses)

## GetGameResponse Class

Get Game Response

```csharp
public class GetGameResponse :
System.IEquatable<TicTacToe.API.Responses.GetGameResponse>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GetGameResponse

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[GetGameResponse](TicTacToe.API.Responses.GetGameResponse.md 'TicTacToe.API.Responses.GetGameResponse')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Responses.GetGameResponse.GetGameResponse(TicTacToe.API.BLL.Models.Game)'></a>

## GetGameResponse(Game) Constructor

Get Game Response

```csharp
public GetGameResponse(TicTacToe.API.BLL.Models.Game Game);
```
#### Parameters

<a name='TicTacToe.API.Responses.GetGameResponse.GetGameResponse(TicTacToe.API.BLL.Models.Game).Game'></a>

`Game` [Game](TicTacToe.API.BLL.Models.Game.md 'TicTacToe.API.BLL.Models.Game')

Information about game
### Properties

<a name='TicTacToe.API.Responses.GetGameResponse.Game'></a>

## GetGameResponse.Game Property

Information about game

```csharp
public TicTacToe.API.BLL.Models.Game Game { get; set; }
```

#### Property Value
[Game](TicTacToe.API.BLL.Models.Game.md 'TicTacToe.API.BLL.Models.Game')