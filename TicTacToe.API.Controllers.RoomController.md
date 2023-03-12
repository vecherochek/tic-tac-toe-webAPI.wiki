#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Controllers](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Controllers)

## RoomController Class

```csharp
public class RoomController : Microsoft.AspNetCore.Mvc.Controller
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; RoomController
### Methods

<a name='TicTacToe.API.Controllers.RoomController.AddPlayerToRoom(System.Guid,TicTacToe.API.Requests.AddPlayerToRoomRequest)'></a>

## RoomController.AddPlayerToRoom(Guid, AddPlayerToRoomRequest) Method

Adding a player to a room

```csharp
public void AddPlayerToRoom(System.Guid roomId, TicTacToe.API.Requests.AddPlayerToRoomRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.RoomController.AddPlayerToRoom(System.Guid,TicTacToe.API.Requests.AddPlayerToRoomRequest).roomId'></a>

`roomId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Room Id

<a name='TicTacToe.API.Controllers.RoomController.AddPlayerToRoom(System.Guid,TicTacToe.API.Requests.AddPlayerToRoomRequest).request'></a>

`request` [AddPlayerToRoomRequest](TicTacToe.API.Requests.AddPlayerToRoomRequest.md 'TicTacToe.API.Requests.AddPlayerToRoomRequest')

Player Id

<a name='TicTacToe.API.Controllers.RoomController.CraeteGame(System.Guid)'></a>

## RoomController.CraeteGame(Guid) Method

Creating a game

```csharp
public TicTacToe.API.Responses.CreateGameResponse CraeteGame(System.Guid roomId);
```
#### Parameters

<a name='TicTacToe.API.Controllers.RoomController.CraeteGame(System.Guid).roomId'></a>

`roomId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Room Id

#### Returns
[CreateGameResponse](TicTacToe.API.Responses.CreateGameResponse.md 'TicTacToe.API.Responses.CreateGameResponse')

<a name='TicTacToe.API.Controllers.RoomController.CreateRoom(TicTacToe.API.Requests.CreateRoomRequest)'></a>

## RoomController.CreateRoom(CreateRoomRequest) Method

Creating a room

```csharp
public TicTacToe.API.Responses.CreateRoomResponse CreateRoom(TicTacToe.API.Requests.CreateRoomRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.RoomController.CreateRoom(TicTacToe.API.Requests.CreateRoomRequest).request'></a>

`request` [CreateRoomRequest](TicTacToe.API.Requests.CreateRoomRequest.md 'TicTacToe.API.Requests.CreateRoomRequest')

Id of the player who created the room

#### Returns
[CreateRoomResponse](TicTacToe.API.Responses.CreateRoomResponse.md 'TicTacToe.API.Responses.CreateRoomResponse')

<a name='TicTacToe.API.Controllers.RoomController.Get(System.Guid)'></a>

## RoomController.Get(Guid) Method

Getting information about a room

```csharp
public TicTacToe.API.Responses.GetRoomResponse Get(System.Guid roomId);
```
#### Parameters

<a name='TicTacToe.API.Controllers.RoomController.Get(System.Guid).roomId'></a>

`roomId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Room Id

#### Returns
[GetRoomResponse](TicTacToe.API.Responses.GetRoomResponse.md 'TicTacToe.API.Responses.GetRoomResponse')

<a name='TicTacToe.API.Controllers.RoomController.LeaveRoom(System.Guid,TicTacToe.API.Requests.AddPlayerToRoomRequest)'></a>

## RoomController.LeaveRoom(Guid, AddPlayerToRoomRequest) Method

Removing a player from a room

```csharp
public void LeaveRoom(System.Guid roomId, TicTacToe.API.Requests.AddPlayerToRoomRequest request);
```
#### Parameters

<a name='TicTacToe.API.Controllers.RoomController.LeaveRoom(System.Guid,TicTacToe.API.Requests.AddPlayerToRoomRequest).roomId'></a>

`roomId` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')

Room Id

<a name='TicTacToe.API.Controllers.RoomController.LeaveRoom(System.Guid,TicTacToe.API.Requests.AddPlayerToRoomRequest).request'></a>

`request` [AddPlayerToRoomRequest](TicTacToe.API.Requests.AddPlayerToRoomRequest.md 'TicTacToe.API.Requests.AddPlayerToRoomRequest')

Player Id