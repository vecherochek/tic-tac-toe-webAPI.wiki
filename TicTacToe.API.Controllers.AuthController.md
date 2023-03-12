#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Controllers](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Controllers)

## AuthController Class

```csharp
public class AuthController : Microsoft.AspNetCore.Mvc.Controller
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; AuthController
### Methods

<a name='TicTacToe.API.Controllers.AuthController.Authorization(TicTacToe.API.Requests.AuthRequest)'></a>

## AuthController.Authorization(AuthRequest) Method

Player Authorization

```csharp
public TicTacToe.API.Responses.AuthResponse Authorization(TicTacToe.API.Requests.AuthRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.AuthController.Authorization(TicTacToe.API.Requests.AuthRequest).request'></a>

`request` [AuthRequest](TicTacToe.API.Requests.AuthRequest.md 'TicTacToe.API.Requests.AuthRequest')

The player's nickname and password from the account

#### Returns
[AuthResponse](TicTacToe.API.Responses.AuthResponse.md 'TicTacToe.API.Responses.AuthResponse')

<a name='TicTacToe.API.Controllers.AuthController.Registartion(TicTacToe.API.Requests.RegistrationRequest)'></a>

## AuthController.Registartion(RegistrationRequest) Method

Registration of a new player

```csharp
public void Registartion(TicTacToe.API.Requests.RegistrationRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.AuthController.Registartion(TicTacToe.API.Requests.RegistrationRequest).request'></a>

`request` [RegistrationRequest](TicTacToe.API.Requests.RegistrationRequest.md 'TicTacToe.API.Requests.RegistrationRequest')

The player's nickname and password from the account