#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Controllers](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Controllers)

## PlayerController Class

```csharp
public class PlayerController : Microsoft.AspNetCore.Mvc.Controller
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; PlayerController
### Methods

<a name='TicTacToe.API.Controllers.PlayerController.DeletePlayer(System.Guid)'></a>

## PlayerController.DeletePlayer(Guid) Method

Deleting a player

```csharp
public void DeletePlayer(System.Guid playerId);
```
#### Parameters

<a name='TicTacToe.API.Controllers.PlayerController.DeletePlayer(System.Guid).playerId'></a>

`playerId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.Controllers.PlayerController.Get(string)'></a>

## PlayerController.Get(string) Method

Getting information about a player by Nickname

```csharp
public TicTacToe.API.Responses.GetPlayerResponse Get(string nickName);
```
#### Parameters

<a name='TicTacToe.API.Controllers.PlayerController.Get(string).nickName'></a>

`nickName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Player nickname

#### Returns
[GetPlayerResponse](TicTacToe.API.Responses.GetPlayerResponse.md 'TicTacToe.API.Responses.GetPlayerResponse')

<a name='TicTacToe.API.Controllers.PlayerController.Get(System.Guid)'></a>

## PlayerController.Get(Guid) Method

Getting information about a player by Id

```csharp
public TicTacToe.API.Responses.GetPlayerResponse Get(System.Guid playerId);
```
#### Parameters

<a name='TicTacToe.API.Controllers.PlayerController.Get(System.Guid).playerId'></a>

`playerId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Player Id

#### Returns
[GetPlayerResponse](TicTacToe.API.Responses.GetPlayerResponse.md 'TicTacToe.API.Responses.GetPlayerResponse')

<a name='TicTacToe.API.Controllers.PlayerController.GetAllPlayers()'></a>

## PlayerController.GetAllPlayers() Method

Getting all the players

```csharp
public TicTacToe.API.Responses.GetAllPlayersListResponse GetAllPlayers();
```

#### Returns
[GetAllPlayersListResponse](TicTacToe.API.Responses.GetAllPlayersListResponse.md 'TicTacToe.API.Responses.GetAllPlayersListResponse')

<a name='TicTacToe.API.Controllers.PlayerController.GetPlayerScore(string)'></a>

## PlayerController.GetPlayerScore(string) Method

Getting information about the player's total account by Nickname

```csharp
public TicTacToe.API.Responses.GetPlayerScoreResponse GetPlayerScore(string nickName);
```
#### Parameters

<a name='TicTacToe.API.Controllers.PlayerController.GetPlayerScore(string).nickName'></a>

`nickName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Player nickname

#### Returns
[GetPlayerScoreResponse](TicTacToe.API.Responses.GetPlayerScoreResponse.md 'TicTacToe.API.Responses.GetPlayerScoreResponse')

<a name='TicTacToe.API.Controllers.PlayerController.GetPlayerScore(System.Guid)'></a>

## PlayerController.GetPlayerScore(Guid) Method

Getting information about the player's total account by Id

```csharp
public TicTacToe.API.Responses.GetPlayerScoreResponse GetPlayerScore(System.Guid playerId);
```
#### Parameters

<a name='TicTacToe.API.Controllers.PlayerController.GetPlayerScore(System.Guid).playerId'></a>

`playerId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Player Id

#### Returns
[GetPlayerScoreResponse](TicTacToe.API.Responses.GetPlayerScoreResponse.md 'TicTacToe.API.Responses.GetPlayerScoreResponse')

<a name='TicTacToe.API.Controllers.PlayerController.UpdatePlayerOnline(System.Guid,TicTacToe.API.Requests.UpdatePlayerOnlineRequest)'></a>

## PlayerController.UpdatePlayerOnline(Guid, UpdatePlayerOnlineRequest) Method

Changing the online player

```csharp
public void UpdatePlayerOnline(System.Guid playerId, TicTacToe.API.Requests.UpdatePlayerOnlineRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.PlayerController.UpdatePlayerOnline(System.Guid,TicTacToe.API.Requests.UpdatePlayerOnlineRequest).playerId'></a>

`playerId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

<a name='TicTacToe.API.Controllers.PlayerController.UpdatePlayerOnline(System.Guid,TicTacToe.API.Requests.UpdatePlayerOnlineRequest).request'></a>

`request` [UpdatePlayerOnlineRequest](TicTacToe.API.Requests.UpdatePlayerOnlineRequest.md 'TicTacToe.API.Requests.UpdatePlayerOnlineRequest')