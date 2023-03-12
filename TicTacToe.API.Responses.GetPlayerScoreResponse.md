#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Responses](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Responses)

## GetPlayerScoreResponse Class

Get Player Score Response

```csharp
public class GetPlayerScoreResponse :
System.IEquatable<TicTacToe.API.Responses.GetPlayerScoreResponse>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GetPlayerScoreResponse

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[GetPlayerScoreResponse](TicTacToe.API.Responses.GetPlayerScoreResponse.md 'TicTacToe.API.Responses.GetPlayerScoreResponse')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Responses.GetPlayerScoreResponse.GetPlayerScoreResponse(TicTacToe.API.BLL.Models.PlayerScore)'></a>

## GetPlayerScoreResponse(PlayerScore) Constructor

Get Player Score Response

```csharp
public GetPlayerScoreResponse(TicTacToe.API.BLL.Models.PlayerScore PlayerScore);
```
#### Parameters

<a name='TicTacToe.API.Responses.GetPlayerScoreResponse.GetPlayerScoreResponse(TicTacToe.API.BLL.Models.PlayerScore).PlayerScore'></a>

`PlayerScore` [PlayerScore](TicTacToe.API.BLL.Models.PlayerScore.md 'TicTacToe.API.BLL.Models.PlayerScore')

Information about player's score
### Properties

<a name='TicTacToe.API.Responses.GetPlayerScoreResponse.PlayerScore'></a>

## GetPlayerScoreResponse.PlayerScore Property

Information about player's score

```csharp
public TicTacToe.API.BLL.Models.PlayerScore PlayerScore { get; set; }
```

#### Property Value
[PlayerScore](TicTacToe.API.BLL.Models.PlayerScore.md 'TicTacToe.API.BLL.Models.PlayerScore')