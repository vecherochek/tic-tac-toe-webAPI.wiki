#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.Requests](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.Requests)

## AuthRequest Class

Auth Request

```csharp
public class AuthRequest :
System.IEquatable<TicTacToe.API.Requests.AuthRequest>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AuthRequest

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[AuthRequest](TicTacToe.API.Requests.AuthRequest.md 'TicTacToe.API.Requests.AuthRequest')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.Requests.AuthRequest.AuthRequest(string,byte[])'></a>

## AuthRequest(string, byte[]) Constructor

Auth Request

```csharp
public AuthRequest(string Nickname, byte[] Password);
```
#### Parameters

<a name='TicTacToe.API.Requests.AuthRequest.AuthRequest(string,byte[]).Nickname'></a>

`Nickname` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Player nickname

<a name='TicTacToe.API.Requests.AuthRequest.AuthRequest(string,byte[]).Password'></a>

`Password` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Player password
### Properties

<a name='TicTacToe.API.Requests.AuthRequest.Nickname'></a>

## AuthRequest.Nickname Property

Player nickname

```csharp
public string Nickname { get; set; }
```

#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='TicTacToe.API.Requests.AuthRequest.Password'></a>

## AuthRequest.Password Property

Player password

```csharp
public byte[] Password { get; set; }
```

#### Property Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')