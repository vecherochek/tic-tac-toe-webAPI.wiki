#### [TicTacToe.API](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki)
### [TicTacToe.API.BLL.Models](https://github.com/vecherochek/tic-tac-toe-webAPI/wiki/TicTacToe.API.BLL.Models)

## Cell Class

Клетка игрового поля

```csharp
public class Cell :
System.IEquatable<TicTacToe.API.BLL.Models.Cell>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Cell

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[Cell](TicTacToe.API.BLL.Models.Cell.md 'TicTacToe.API.BLL.Models.Cell')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')
### Constructors

<a name='TicTacToe.API.BLL.Models.Cell.Cell(int,int)'></a>

## Cell(int, int) Constructor

Клетка игрового поля

```csharp
public Cell(int X, int Y);
```
#### Parameters

<a name='TicTacToe.API.BLL.Models.Cell.Cell(int,int).X'></a>

`X` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

x-координата

<a name='TicTacToe.API.BLL.Models.Cell.Cell(int,int).Y'></a>

`Y` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

y-координата
### Properties

<a name='TicTacToe.API.BLL.Models.Cell.X'></a>

## Cell.X Property

x-координата

```csharp
public int X { get; set; }
```

#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

<a name='TicTacToe.API.BLL.Models.Cell.Y'></a>

## Cell.Y Property

y-координата

```csharp
public int Y { get; set; }
```

#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')