#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Controllers](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Controllers)

## GameController Class

```csharp
public class GameController : Microsoft.AspNetCore.Mvc.Controller
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; GameController
### Methods

<a name='TicTacToe.API.Controllers.GameController.Get(System.Guid)'></a>

## GameController.Get(Guid) Method

Getting information about the game by Id

```csharp
public TicTacToe.API.Responses.GetGameResponse Get(System.Guid gameId);
```
#### Parameters

<a name='TicTacToe.API.Controllers.GameController.Get(System.Guid).gameId'></a>

`gameId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Game Id

#### Returns
[GetGameResponse](TicTacToe.API.Responses.GetGameResponse.md 'TicTacToe.API.Responses.GetGameResponse')

<a name='TicTacToe.API.Controllers.GameController.MakeStep(System.Guid,TicTacToe.API.Requests.MakeStepRequest)'></a>

## GameController.MakeStep(Guid, MakeStepRequest) Method

Make a move

```csharp
public void MakeStep(System.Guid gameId, TicTacToe.API.Requests.MakeStepRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.GameController.MakeStep(System.Guid,TicTacToe.API.Requests.MakeStepRequest).gameId'></a>

`gameId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Id of the game in which you need to make a step

<a name='TicTacToe.API.Controllers.GameController.MakeStep(System.Guid,TicTacToe.API.Requests.MakeStepRequest).request'></a>

`request` [MakeStepRequest](TicTacToe.API.Requests.MakeStepRequest.md 'TicTacToe.API.Requests.MakeStepRequest')

Step Information