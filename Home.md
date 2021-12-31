# Mate

<table>
<tbody>
<tr>
<td><a href="#chess">Chess</a></td>
<td><a href="#files">Files</a></td>
</tr>
<tr>
<td><a href="#game">Game</a></td>
<td><a href="#ichess">IChess</a></td>
</tr>
<tr>
<td><a href="#igame">IGame</a></td>
<td><a href="#ipiece">IPiece</a></td>
</tr>
<tr>
<td><a href="#move">Move</a></td>
<td><a href="#moveentry">MoveEntry</a></td>
</tr>
<tr>
<td><a href="#movetype">MoveType</a></td>
<td><a href="#outcome">Outcome</a></td>
</tr>
<tr>
<td><a href="#piece">Piece</a></td>
<td><a href="#ranks">Ranks</a></td>
</tr>
<tr>
<td><a href="#royalty">Royalty</a></td>
<td><a href="#square">Square</a></td>
</tr>
<tr>
<td><a href="#through">Through</a></td>
<td><a href="#board">Board</a></td>
</tr>
<tr>
<td><a href="#standard\`1">Standard\`1</a></td>
<td><a href="#bishop">Bishop</a></td>
</tr>
<tr>
<td><a href="#king">King</a></td>
<td><a href="#knight">Knight</a></td>
</tr>
<tr>
<td><a href="#pawn">Pawn</a></td>
<td><a href="#queen">Queen</a></td>
</tr>
<tr>
<td><a href="#rook">Rook</a></td>
<td><a href="#classical">Classical</a></td>
</tr>
<tr>
<td><a href="#custom">Custom</a></td>
<td><a href="#attacking">Attacking</a></td>
</tr>
<tr>
<td><a href="#helper">Helper</a></td>
<td><a href="#legality">Legality</a></td>
</tr>
<tr>
<td><a href="#maneuverability">Maneuverability</a></td>
<td><a href="#setup">Setup</a></td>
</tr>
<tr>
<td><a href="#castling">Castling</a></td>
<td><a href="#pawnpassant">PawnPassant</a></td>
</tr>
<tr>
<td><a href="#pawnrush">PawnRush</a></td>
</tr>
</tbody>
</table>


## Chess

Implements <a href="#chess">Chess</a>, and it's basic rules.

### _moveEntries

List of <a href="#moveentry">MoveEntry</a> objects, invisible to users.

#### Returns



### Constructor

Creates a new <a href="#chess">Chess</a> object, with no pieces.

### Constructor(position, moveEntries)

Creates a new instance with given position, containing the given moveEntries.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A read-only <a href="#ipiece">IPiece</a> dictionary. |
| moveEntries | *System.Collections.Generic.IReadOnlyCollection{Mate.Core.Abstractions.MoveEntry}*<br>A read-only collection of <a href="#moveentry">MoveEntry</a> instances. |

### Constructor(position)

Creates a new <a href="#chess">Chess</a> object with a given position

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given position. |

### Add(entry)

Adds a new entry to current game of <a href="#chess">Chess</a>.

| Name | Description |
| ---- | ----------- |
| entry | *Mate.Core.Abstractions.MoveEntry*<br>A pre-processed <a href="#moveentry">MoveEntry</a>. |

#### Returns

 if the move entry was properly added.

### AllMoves(color)

All moves, legal or illegal, currently available to a player, based on the given color of their pieces.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br> for white,  for black. |

#### Returns

A read-only collection of <a href="#move">Move</a> instances.

### AvailableMoves(color)

Currently available moves to a player, based on the given color of their pieces.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br> for white,  for black. |

#### Returns

A read-only collection of <a href="#move">Move</a> instances.

### Board

Chessboard, invisible to users.

#### Value



### Clear(square)

Clears the given square from its <a href="#ipiece">IPiece</a>.

| Name | Description |
| ---- | ----------- |
| square | *Mate.Core.Abstractions.Square*<br>A given <a href="#square">Square</a>. |

*System.ArgumentException:* If the given square is unoccupied, an exception is thrown.

### Mate#Core#Abstractions#IChess#AvailableMoves(c)

Associates <a href="#ichess.availablemoves(system.boolean)">IChess.AvailableMoves(System.Boolean)</a> with <a href="#chess.availablemoves(system.boolean)">Chess.AvailableMoves(System.Boolean)</a>.

| Name | Description |
| ---- | ----------- |
| c | *System.Boolean*<br> |

#### Returns



### Mate#Core#Abstractions#IChess#MoveEntries

Associates <a href="#ichess.moveentries">IChess.MoveEntries</a> with <a href="#chess.moveentries">Chess.MoveEntries</a>.

### Mate#Core#Abstractions#IChess#Position

Associates <a href="#ichess.position">IChess.Position</a> with <a href="#chess.position">Chess.Position</a>.

### Mate#Core#Abstractions#IChess#Process(m, p)

Associates <a href="#ichess.process(mate.core.abstractions.move,mate.core.abstractions.ipiece@)">IChess.Process(Mate.Core.Abstractions.Move,Mate.Core.Abstractions.IPiece@)</a> with <a href="#chess.process(mate.core.abstractions.move,mate.core.abstractions.ipiece@)">Chess.Process(Mate.Core.Abstractions.Move,Mate.Core.Abstractions.IPiece@)</a>.

| Name | Description |
| ---- | ----------- |
| m | *Mate.Core.Abstractions.Move*<br> |
| p | *Mate.Core.Abstractions.IPiece@*<br> |

#### Returns



### MoveEntries

A <a href="#moveentry">MoveEntry</a> read-only collection of all past <a href="#move">Move</a> instances processed by the <a href="#chess">Chess</a> game.

#### Returns



### PlaceAt(square, piece)

Places a given piece at a given square.

| Name | Description |
| ---- | ----------- |
| square | *Mate.Core.Abstractions.Square*<br>A given <a href="#square">Square</a>. |
| piece | *Mate.Core.Abstractions.IPiece*<br>A given <a href="#ipiece">IPiece</a> instance. |

*System.ArgumentException:* If the given square is taken, an exception is thrown.

### Position

The current position on the <a href="#chess.board">Chess.Board</a>.

#### Value



### Process(move, piece)

Process a given move, if it is available to the player.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#move">Move</a> instance. |
| piece | *Mate.Core.Abstractions.IPiece@*<br>If the processed move removes a piece from the game,  a reference to it. |

#### Returns

 if the move is processed properly. Otherwise, .


## Files

Defines all Files within a Chess board.

### a

A File.

### b

B File

### c

C File

### d

D File

### e

E File

### f

F File

### g

G File

### h

H File


## Game

Abstract implementation of a game of <a href="#game.chess">Game.Chess</a>.

### _captured

A list of captured <a href="#ipiece">IPiece</a> instances.

### _moves

The notational list of moves played each move.

### Constructor(currentMove, currentPlayer, rules)

Creates a new <a href="#game">Game</a> instance.

| Name | Description |
| ---- | ----------- |
| currentMove | *System.Int32*<br>Sets the <a href="#game.movecount">Game.MoveCount</a>, starting at . |
| currentPlayer | *System.Boolean*<br>Sets the <a href="#game.currentplayer">Game.CurrentPlayer</a>. |
| rules | *Mate.Core.Abstractions.IChess*<br>A given <a href="#ichess">IChess</a> instance. |

*System.ArgumentOutOfRangeException:* If currentMove is negative.

### Chess

The current <a href="#ichess">IChess</a> rules of the game.

### CurrentPlayer

The current player to make a move.

#### Value

 for player with white pieces,  for player with black pieces.

### GetScore

Calculates the current score, based on the <a href="#game._captured">Game._captured</a> pieces. Calculation is based on the <a href="#ipiece">IPiece</a> implementation, as well as <a href="#ipiece.color">IPiece.Color</a>. 
- <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> - 1 point.
- <a href="#mate.core.elements.pieces.bishop">Mate.Core.Elements.Pieces.Bishop</a> or <a href="#mate.core.elements.pieces.knight">Mate.Core.Elements.Pieces.Knight</a> - 3 points.
- <a href="#mate.core.elements.pieces.rook">Mate.Core.Elements.Pieces.Rook</a> - 5 points.
- <a href="#mate.core.elements.pieces.queen">Mate.Core.Elements.Pieces.Queen</a> - 9 points.


#### Value

Based on current <a href="#game">Game</a> implementation.

### MoveCount

The current move being played in the <a href="#game">Game</a>.

#### Value

A game move is a sequence of turns taken by players since the start of the game. Differently then what's usual in chess, it will start at .

### Outcome

The <a href="#game.outcome">Game.Outcome</a>.

### ProcessMove(move)

Process a given move, depending on the <a href="#game.chess">Game.Chess</a> rules, as well as the <a href="#game.currentplayer">Game.CurrentPlayer</a>.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A legal <a href="#move">Move</a> currently available to <a href="#game.currentplayer">Game.CurrentPlayer</a>. |

#### Returns

 if move was properly processed. Otherwise, .


## IChess

<a href="#ichess">IChess</a> interface.

### AvailableMoves(color)

Currently available moves to a player, based on the given color of their pieces.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white, false for black. |

#### Returns

A read-only collection of <a href="#move">Move</a> objects.

### MoveEntries

A collection of all the move entries in a game o <a href="#chess">Chess</a>.

#### Value



### Position

A position on the <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>.

#### Value



### Process(move, piece)

Process a given move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#move">Move</a> instance. |
| piece | *Mate.Core.Abstractions.IPiece@*<br>If the given move removes a piece from the game,  a reference to it. |

#### Returns

 if move is processed. Otherwise, .


## IGame

<a href="#igame">IGame</a> interface.

### AvailableMoves

List of <a href="#move">Move</a> instances available for <a href="#igame.currentplayer">IGame.CurrentPlayer</a>.

#### Returns

A read-only collection of <a href="#move">Move</a> instances.

### CapturedPieces

A collection of captured <a href="#ipiece">IPiece</a> instances.

### CurrentPlayer

The current player to make the next move.

#### Value

 for player with white pieces. Otherwise, player with black pieces.

### MoveCount

The current move count being played on this <a href="#igame">IGame</a> instance, starting at zero.

#### Value

A game move is a sequence of turns taken by players since the start of the game. Differently then what's usual in chess, it will start at .

### MoveEntries

A collection of all the move entries in a game o <a href="#chess">Chess</a>.

#### Value

A read-only collection of processed <a href="#moveentry">MoveEntry</a> instances.

### Moves

Notational list of moves, occuring at each chess <a href="#igame.movecount">IGame.MoveCount</a>.

### Outcome

The <a href="#igame.outcome">IGame.Outcome</a>.

### Position

The current position on the <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>.

#### Value

A read-only dictionary of <a href="#square">Square</a>-<a href="#ipiece">IPiece</a> pairs.

### ProcessMove(move)

Process the given move, if it is possible.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#move">Move</a>. |

#### Returns

True if the move was properly processed. Otherwise, False.

### Score

The <a href="#igame">IGame</a> current score, calculated based on the <a href="#igame.capturedpieces">IGame.CapturedPieces</a>.

#### Value

Positive values favor the player with the white pieces, while negative values favor the player with black pieces. Piece value is set by the current <a href="#igame">IGame</a> class implementation.


## IPiece

<a href="#piece">Piece</a> interface.

### AvailableMoves(position)

Return all basic <a href="#move">Move</a>'s available for <a href="#ipiece">IPiece</a> at a given position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>Dictionary containing <a href="#ipiece">IPiece</a>'s at various <a href="#square">Square</a>'s. |

#### Returns



### Color

Associated color of <a href="#ipiece">IPiece</a>.

#### Value

`true` if the <a href="#ipiece">IPiece</a> is white. `false` otherwise.


## Move

Defines a Move available for a given <a href="#ipiece">IPiece</a>.

### Constructor(origin, destination, type)

A move must contain the origin of a <a href="#piece">Piece</a>, the destination destination, and the associated <a href="#movetype">MoveType</a>.

| Name | Description |
| ---- | ----------- |
| origin | *Mate.Core.Abstractions.Square*<br><a href="#piece">Piece</a> original <a href="#square">Square</a>. |
| destination | *Mate.Core.Abstractions.Square*<br>The new <a href="#square">Square</a> |
| type | *Mate.Core.Abstractions.MoveType*<br>The <a href="#movetype">MoveType</a>, so that it can be properly managed. |

### Equals(obj)

<a href="#move.equals(system.object)">Move.Equals(System.Object)</a> override, comparing this instance to a given obj.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br>A given . |

#### Returns

 if both are <a href="#move">Move</a> instances with matching properties.

### FromSquare

Origin <a href="#square">Square</a>.

#### Value



### GetHashCode

<a href="#move.gethashcode">Move.GetHashCode</a> override for <a href="#move">Move</a>.

#### Returns



### ToSquare

Destination <a href="#square">Square</a>.

#### Value



### Type

Associated <a href="#movetype">MoveType</a>.

#### Value




## MoveEntry

Records a <a href="#moveentry.move">MoveEntry.Move</a> entry applied to a <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a> state.

### Constructor(move, board)

Generates a new instance from a given move and a given board, based on <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#moveentry.move">MoveEntry.Move</a>. |
| board | *Mate.Core.Elements.Board*<br>A given <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>. |

### Constructor(move, position)

Creates a new move entry applied to a given position.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A <a href="#moveentry.move">MoveEntry.Move</a> applied to position. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns



### board

The recorded <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>.

#### Value



### Move

The recorded <a href="#moveentry.move">MoveEntry.Move</a> entry.

#### Value



### Position

The recorded <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>.

#### Value




## MoveType

Defines all types of moves in a Chess game.

### Capture

When a <a href="#piece">Piece</a> moves to an <a href="#square">Square</a> occupied another <a href="#piece">Piece</a> of opposite <a href="#piece.color">Piece.Color</a>.

### Castle

A <a href="#mate.core.elements.pieces.king">Mate.Core.Elements.Pieces.King</a> move hides behind a <a href="#mate.core.elements.pieces.rook">Mate.Core.Elements.Pieces.Rook</a> of same <a href="#piece.color">Piece.Color</a>.

### Normal

When a <a href="#piece">Piece</a> moves to an unoccupied <a href="#square">Square</a>.

### Passant

A <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> move executed under special circumstances.

### PromoteToBishop

A move where a <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> promotes to a <a href="#mate.core.elements.pieces.bishop">Mate.Core.Elements.Pieces.Bishop</a>.

### PromoteToKnight

A move where a <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> promotes to a <a href="#mate.core.elements.pieces.knight">Mate.Core.Elements.Pieces.Knight</a>.

### PromoteToQueen

A move where a <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> promotes to a <a href="#mate.core.elements.pieces.queen">Mate.Core.Elements.Pieces.Queen</a>.

### PromoteToRook

A move where a <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> promotes to a <a href="#mate.core.elements.pieces.rook">Mate.Core.Elements.Pieces.Rook</a>.

### Rush

A <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> rush move, available if the pawn has not yet moved.


## Outcome

Defines all possible outcomes of a <a href="#igame">IGame</a> of <a href="#ichess">IChess</a>.

### Checked

The current player is under check. The <a href="#outcome">Outcome</a> is undecided.

### Checkmate

The <a href="#igame.currentplayer">IGame.CurrentPlayer</a> is checkmated. The <a href="#igame">IGame</a> is over.

### Game

The game is on. The <a href="#outcome">Outcome</a> is undecided.

### Stalemate

The game has stalemated. It is a draw. See the current <a href="#igame">IGame</a> implementation for more information. The <a href="#igame">IGame</a> is over.


## Piece

Proxies <a href="#ipiece">IPiece</a> and hides its members.

### Constructor(color)

Creates a new <a href="#piece">Piece</a> object, of a given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>White if . Black otherwise. |

### AvailableMoves(position)

Return all basic <a href="#move">Move</a>'s available for <a href="#piece">Piece</a> at a given position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>Dictionary containing <a href="#ipiece">IPiece</a>'s at various <a href="#square">Square</a>'s |

#### Returns



### Color

Associated color of <a href="#piece">Piece</a>.

#### Value

`true` if the <a href="#piece">Piece</a> is white. `false` otherwise.

### GetSquareFrom(position)

Gets the <a href="#square">Square</a> where <a href="#piece">Piece</a> is placed, based on a given position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A read-only <a href="#ipiece">IPiece</a> dictionary. |

#### Returns



### Mate#Core#Abstractions#IPiece#AvailableMoves(System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece})

Associate <a href="#ipiece.availablemoves(system.collections.generic.ireadonlydictionary{mate.core.abstractions.square,mate.core.abstractions.ipiece})">IPiece.AvailableMoves(System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece})</a> to <a href="#piece.availablemoves(system.collections.generic.ireadonlydictionary{mate.core.abstractions.square,mate.core.abstractions.ipiece})">Piece.AvailableMoves(System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece})</a>.

### Mate#Core#Abstractions#IPiece#Color

Associate <a href="#ipiece.color">IPiece.Color</a> to <a href="#piece.color">Piece.Color</a>.


## Ranks

Defines all Ranks within a Chess board.

### eight

Eighth Rank

### five

Fifth Rank

### four

Forth Rank

### one

First Rank

### seven

Seventh Rank

### six

Sixth Rank

### three

Third Rank

### two

Second Rank


## Royalty

Implements a <a href="#piece">Piece</a> belonging to royalty.

### Constructor(color)

Creates a new <a href="#piece">Piece</a> belonging to royalty.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### RoyalAttack(position, numberOfSquares)

Attacks a certain numberOfSquares<a href="#through">Through</a> all directions, based on a given position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>An <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |
| numberOfSquares | *System.UInt32*<br>A number of squares. |

#### Returns




## Square

Defines a <a href="#square">Square</a>, and its basic properties.

### Constructor(f, r)

Builds a new <a href="#square">Square</a> with given <a href="#files">Files</a> File and <a href="#ranks">Ranks</a> Rank.

| Name | Description |
| ---- | ----------- |
| f | *Mate.Core.Abstractions.Files*<br>Set the <a href="#square">Square</a>'s File. |
| r | *Mate.Core.Abstractions.Ranks*<br>Set the <a href="#square">Square</a>'s Rank. |

#### Returns



### Constructor(square)

Builds a new <a href="#square">Square</a> from a given square.

| Name | Description |
| ---- | ----------- |
| square | *Mate.Core.Abstractions.Square*<br>New <a href="#square.file">Square.File</a> and <a href="#square.file">Square.File</a> will be the same as square.File.File and square.Rank.Rank. |

#### Returns



### Color

Returns value indicating the <a href="#square">Square</a>' color.

#### Returns

`true` if the <a href="#square">Square</a> is white. `false` otherwise.

### File

Returns a value indicating the <a href="#square">Square</a>'s <a href="#files">Files</a>.

#### Value



### GetColor

<a href="#square">Square</a> color is a function of its <a href="#square.file">Square.File</a> and <a href="#square.rank">Square.Rank</a>.

#### Returns



### IsSameFileAs(p)

Indicates if two <a href="#square">Square</a>'s have the same File.

| Name | Description |
| ---- | ----------- |
| p | *Mate.Core.Abstractions.Square*<br> |

#### Returns



### IsSameRankAs(p)

Indicates if two <a href="#square">Square</a>'s have the same Rank.

| Name | Description |
| ---- | ----------- |
| p | *Mate.Core.Abstractions.Square*<br> |

#### Returns



### IsSameSquareAs(p)

Indicates if two <a href="#square">Square</a>'s have the same File and Rank.

| Name | Description |
| ---- | ----------- |
| p | *Mate.Core.Abstractions.Square*<br> |

#### Returns



### Rank

Returns a value indicating the <a href="#square">Square</a>'s <a href="#ranks">Ranks</a>.

#### Value




## Through

Defines all possible orientations of movements through the board.

### Files

Along the <a href="#through.files">Through.Files</a>.

### MainDiagonal

Advancing through <a href="#through.files">Through.Files</a> and <a href="#through.ranks">Through.Ranks</a> simultaneously.

### OppositeDiagonal

Retreating through <a href="#through.files">Through.Files</a> and advancing through <a href="#through.ranks">Through.Ranks</a> simultaneously.

### Ranks

Along the <a href="#through.ranks">Through.Ranks</a>.


## Board

Defines a chess <a href="#board">Board</a> and its properties.

### Constructor

Creates a new <a href="#board">Board</a> object with no <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a>'s.

#### Returns



### Constructor(position)

Creates a new instance of <a href="#board">Board</a>, containing a complete copy of given position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A read-only dictionary of <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a> instances placed in <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a> instances. |

### Pieces

The Dictionary of <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a>'s on the board, based on their <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>.

#### Returns



### Position

Get the current position on the <a href="#board">Board</a>.

#### Value




## Standard\`1

Implements a standard, two players, <a href="#mate.core.abstractions.game">Mate.Core.Abstractions.Game</a>, following the given TChess rules.

#### Type Parameters

- TChess - A given <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a> rules implementation. It must have a parameterless constructor.

### Constructor

Creates a new <a href="#standard\`1">Standard\`1</a><a href="#mate.core.abstractions.game">Mate.Core.Abstractions.Game</a> instance, to be played according to the given TChess rules. 
- Player with white pieces starts first.
- Each move is a composition of a <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> done by each player.
- After each move, the <a href="#mate.core.abstractions.game.movecount">Mate.Core.Abstractions.Game.MoveCount</a> counter is increased by one.
- The game ends when there are no available moves for a given player.
- The game is a <a href="#mate.core.abstractions.outcome.stalemate">Mate.Core.Abstractions.Outcome.Stalemate</a> if the player with no moves is not checked.
- The game is a <a href="#mate.core.abstractions.outcome.checkmate">Mate.Core.Abstractions.Outcome.Checkmate</a> if the player with no moves is checked. In this case, the other player wins.
- <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a> setup and maneuverability rules are set by the given TChess instance.


### ProcessMove(move)

Process a given move, according to the <a href="#mate.core.abstractions.game.currentplayer">Mate.Core.Abstractions.Game.CurrentPlayer</a>, the given TChess.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A legal <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |

#### Returns

 if the move was processed. Otherwise, return .

*System.Collections.Generic.KeyNotFoundException:* Performing a move where <a href="#mate.core.abstractions.move.fromsquare">Mate.Core.Abstractions.Move.FromSquare</a> is empty yields an exception.


## Bishop

Implements the <a href="#bishop">Bishop</a> piece.

### Constructor(color)

Creates a <a href="#bishop">Bishop</a> piece of given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### AvailableMoves(position)

Returns all moves available for a <a href="#bishop">Bishop</a> based on a board position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns




## King

Implements the <a href="#king">King</a> piece.

### Constructor(color)

Creates a <a href="#king">King</a> piece of given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### AvailableMoves(position)

Returns all moves available for a <a href="#king">King</a> based on a board position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns




## Knight

Implements the <a href="#knight">Knight</a> piece.

### Constructor(color)

Creates a <a href="#knight">Knight</a> piece of given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### AvailableMoves(position)

Returns all moves available for a <a href="#knight">Knight</a> based on a board position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns




## Pawn

Implements the <a href="#pawn">Pawn</a> piece.

### Constructor(color)

Creates a <a href="#pawn">Pawn</a> piece of given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### AvailableMoves(position)

Returns all moves available for a <a href="#pawn">Pawn</a> based on a board position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns



### PawnAttack(position)

Given a position, attacks adjacent diagonals, according to <a href="#mate.core.abstractions.ipiece.color">Mate.Core.Abstractions.IPiece.Color</a>.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns

Returns only <a href="#mate.core.abstractions.movetype.capture">Mate.Core.Abstractions.MoveType.Capture</a>.

### PawnMoveForward(position)

Given a position, checks for pawn single <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a> move, according to <a href="#mate.core.abstractions.ipiece.color">Mate.Core.Abstractions.IPiece.Color</a>.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns

Returns only <a href="#mate.core.abstractions.movetype.normal">Mate.Core.Abstractions.MoveType.Normal</a>.

### UpdateToPromotions(move)

Updates a <a href="#pawn">Pawn</a>move to a list of all available promotions, depending on their <a href="#mate.core.abstractions.move.tosquare">Mate.Core.Abstractions.Move.ToSquare</a> and <a href="#mate.core.abstractions.ipiece.color">Mate.Core.Abstractions.IPiece.Color</a>.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br> |

#### Returns

Either a read-only collection containing move or a list of updated moves.


## Queen

Implements the <a href="#queen">Queen</a> piece.

### Constructor(color)

Creates a <a href="#queen">Queen</a> piece of given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### AvailableMoves(position)

Returns all moves available for a <a href="#queen">Queen</a> based on a board position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns




## Rook

Implements the <a href="#rook">Rook</a> piece.

### Constructor(color)

Creates a <a href="#rook">Rook</a> piece of given color.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br>True for white. Black otherwise. |

#### Returns



### AvailableMoves(position)

Returns all moves available for a <a href="#rook">Rook</a> based on a board position.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns




## Classical

Implements the <a href="#classical">Classical</a> set of chess rules.

### Constructor

Creates a new <a href="#classical">Classical</a> set of chess rules.

### StandardPosition

Creates the <a href="#classical">Classical</a><a href="#mate.core.abstractions.chess.position">Mate.Core.Abstractions.Chess.Position</a>.

#### Returns

A read-only dictionary of <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>-<a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a> pairs.


## Custom

Defines a fully customizable game of chess. Special moves can be enabled and / or disabled and pieces can be set to any given configuration. Configuration are passed through via constructor.

### Constructor(custom)

Copy constructor for <a href="#custom">Custom</a> class.

| Name | Description |
| ---- | ----------- |
| custom | *Mate.Core.Elements.Rules.Custom*<br>A given <a href="#custom">Custom</a> instance. |

### Constructor(position, bannedMoves)

Instantiate a new <a href="#custom">Custom</a> game of chess with the give  on the board, as well as a given list of banned  entries.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A read-only dictionary of pieces. |
| bannedMoves | *System.Collections.Generic.HashSet{Mate.Core.Abstractions.MoveType}*<br>A list of banned <a href="#mate.core.abstractions.movetype">Mate.Core.Abstractions.MoveType</a> entries. |

### Constructor(position)

Instantiate a new <a href="#custom">Custom</a> game of chess with the give  on the board.

| Name | Description |
| ---- | ----------- |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A read-only dictionary of pieces. |

### AllMoves(color)

All possible moves for player with pieces of the given color, whether or not their are legal.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br> for white,  for black. |

#### Returns

A read-only collection of <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> instances.

### AvailableMoves(color)

Currently available moves for player with pieces of the given , based on the list of banned moves.

| Name | Description |
| ---- | ----------- |
| color | *System.Boolean*<br> for white,  for black. |

#### Returns

A read-only collection of <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> instances.

*System.NotImplementedException:* This method is not yet implemented.

### BannedMoves

List of banned moves. Instanced on construction. <a href="#mate.core.abstractions.movetype">Mate.Core.Abstractions.MoveType</a>'s on this list are not allowed.

### Process(move, piece)

Process the given move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |
| piece | *Mate.Core.Abstractions.IPiece@*<br>A reference to a possibly captured piece. |

#### Returns

 if the move was processed correctly. Otherwise, returns .

### ProcessCapture(move)

Process a <a href="#mate.core.abstractions.movetype.capture">Mate.Core.Abstractions.MoveType.Capture</a>move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |

### ProcessCastle(move)

Process a <a href="#mate.core.abstractions.movetype.castle">Mate.Core.Abstractions.MoveType.Castle</a>move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |

### ProcessEnPassant(move, rushedPawn)

Process a <a href="#mate.core.abstractions.movetype.passant">Mate.Core.Abstractions.MoveType.Passant</a>move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |
| rushedPawn | *Mate.Core.Abstractions.IPiece@*<br>The captured <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a>. |

### ProcessNormal(move)

Process a <a href="#mate.core.abstractions.movetype.normal">Mate.Core.Abstractions.MoveType.Normal</a>move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |

### ProcessPromotion(move, piece)

Process any promotion move.

| Name | Description |
| ---- | ----------- |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> whose <a href="#mate.core.abstractions.move.type">Mate.Core.Abstractions.Move.Type</a> is either <a href="#mate.core.abstractions.movetype.promotetoknight">Mate.Core.Abstractions.MoveType.PromoteToKnight</a>, <a href="#mate.core.abstractions.movetype.promotetobishop">Mate.Core.Abstractions.MoveType.PromoteToBishop</a>, <a href="#mate.core.abstractions.movetype.promotetorook">Mate.Core.Abstractions.MoveType.PromoteToRook</a> or <a href="#mate.core.abstractions.movetype.promotetoqueen">Mate.Core.Abstractions.MoveType.PromoteToQueen</a>. |
| piece | *Mate.Core.Abstractions.IPiece@*<br>Returns a reference to the captured <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a>. |


## Attacking

Provide extension methods for <a href="#mate.core.abstractions.piece">Mate.Core.Abstractions.Piece</a> attack logic in a given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>.

### Attack(piece, orientation, position, sense, range)

Attack all squares through a certain direction.

| Name | Description |
| ---- | ----------- |
| piece | *Mate.Core.Abstractions.Piece*<br>Attacking <a href="#mate.core.abstractions.piece">Mate.Core.Abstractions.Piece</a>. |
| orientation | *Mate.Core.Abstractions.Through*<br>Attack orientation. |
| position | *System.Boolean*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |
| sense | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>True if the attack sense follows the orientation. False otherwise. |
| range | *System.UInt32*<br>The range of the attack. Indicates how deep the attack is relative to <a href="#mate.core.abstractions.piece.getsquarefrom(system.collections.generic.ireadonlydictionary{mate.core.abstractions.square,mate.core.abstractions.ipiece})">Mate.Core.Abstractions.Piece.GetSquareFrom(System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece})</a>. |

#### Returns

A read-only <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> collection.

### Attack(originSquare, orientation, sense, position)

Attack all squares through a certain direction, based on their distance from originSquare.

| Name | Description |
| ---- | ----------- |
| originSquare | *Mate.Core.Abstractions.Square*<br>Attacker square, based on position. |
| orientation | *Mate.Core.Abstractions.Through*<br>Attack orientation. |
| sense | *System.Boolean*<br>True if the attack sense follows the orientation. False otherwise. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns



### AttackSquare(piece, square, position)

Returns the corresponding <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> associated with piece, attacking a square, based on the given position.

| Name | Description |
| ---- | ----------- |
| piece | *Mate.Core.Abstractions.Piece*<br>Attacking <a href="#mate.core.abstractions.piece">Mate.Core.Abstractions.Piece</a>. |
| square | *Mate.Core.Abstractions.Square*<br>Attacked <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns

The corresponding <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> associated with this attack.

### AttackSquare(originSquare, square, position)

Internal logic for determing the corresponding <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> for an attack being mounted from originSquare to square, based on the given position.

| Name | Description |
| ---- | ----------- |
| originSquare | *Mate.Core.Abstractions.Square*<br>Attacker square, based on position. |
| square | *Mate.Core.Abstractions.Square*<br>Attacked <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns




## Helper

Provide helper extensions for managing the core library.

### AddNonNull\`\`1(list, value)

Adds a non-null value at the end of the list.

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.HashSet{\`\`0}*<br> |
| value | *\`\`0*<br> |

#### Type Parameters

- T - 

### HasMoved(piece, position, moveEntries)

Checks if piece has moved.

| Name | Description |
| ---- | ----------- |
| piece | *Mate.Core.Abstractions.IPiece*<br> |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |
| moveEntries | *System.Collections.Generic.IReadOnlyCollection{Mate.Core.Abstractions.MoveEntry}*<br>A read-only <a href="#mate.core.abstractions.moveentry">Mate.Core.Abstractions.MoveEntry</a> collection of previously proccessed moves. |

#### Returns



### InBetweenSquares(s1, s2)

Returns all <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>'s on the same rank between two files.

| Name | Description |
| ---- | ----------- |
| s1 | *Mate.Core.Abstractions.Square*<br> |
| s2 | *Mate.Core.Abstractions.Square*<br> |

#### Returns



*System.ArgumentException:* Throws an exception when s1 are s2 ar on the different <a href="#mate.core.abstractions.ranks">Mate.Core.Abstractions.Ranks</a> or when they are the same <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>.

### Unify\`\`1(firstCollection, secondCollection)

Creates a new read-only collection containing all T items in firstCollection and in secondCollection, while excluding duplicates.

| Name | Description |
| ---- | ----------- |
| firstCollection | *System.Collections.Generic.IReadOnlyCollection{\`\`0}*<br> |
| secondCollection | *System.Collections.Generic.IReadOnlyCollection{\`\`0}*<br> |

#### Type Parameters

- T - 

#### Returns




## Legality

Provides extension methods for check and <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a> legality checking in a <a href="#mate.core.abstractions.game">Mate.Core.Abstractions.Game</a> of <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a>.

### IsCastlingLegal\`\`1(chess, move)

Checks if castling is legal or not, for a given castles move.

#### Type Parameters

- TChess - Derived type. chess must be TChess.

| Name | Description |
| ---- | ----------- |
| chess | *Mate.Core.Abstractions.IChess*<br>A given set of <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a> rules. |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |

#### Returns

 if the move is legal. Otherwise, .

### IsChecked\`\`1(chess, player)

Checks if player is currently under check.

#### Type Parameters

- TChess - Derived type. chess must be TChess.

| Name | Description |
| ---- | ----------- |
| chess | *Mate.Core.Abstractions.IChess*<br>A <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a> board. |
| player | *System.Boolean*<br> for player with white pieces. Otherwise, black. |

#### Returns

 if player is checked. Otherwise, .

### IsLegal\`\`1(chess, move)

Checks if a move is legal (does not place own king under check).

#### Type Parameters

- TChess - Derived type. chess must be TChess.

| Name | Description |
| ---- | ----------- |
| chess | *Mate.Core.Abstractions.IChess*<br>A given set of <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a> rules. |
| move | *Mate.Core.Abstractions.Move*<br>A given <a href="#mate.core.abstractions.move">Mate.Core.Abstractions.Move</a>. |

#### Returns

 if the move is legal. Otherwise, .

*System.ArgumentException:* chess must be a TChess instance.


## Maneuverability

Provides extension methods for maneuvers in a chess <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>.

### Maneuver(square, orientation, numberOfSquares)

Returns the destination <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a> by moving a certain numberOfSquares through an orientation from origin square.

| Name | Description |
| ---- | ----------- |
| square | *Mate.Core.Abstractions.Square*<br>Origin square. |
| orientation | *Mate.Core.Abstractions.Through*<br>The move orientation. |
| numberOfSquares | *System.Int32*<br>Number of squares. A negative number indicates a change in sense. |

#### Returns



### MovePlus(square, numberOfFiles, numberOfRanks)

Returns the destination <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a> by moving a certain numberOfFiles and a certain numberOfRanks from origin square.

| Name | Description |
| ---- | ----------- |
| square | *Mate.Core.Abstractions.Square*<br>Origin square. |
| numberOfFiles | *System.Int32*<br>Number of <a href="#mate.core.abstractions.files">Mate.Core.Abstractions.Files</a>. A negative number indicates a change in sense. |
| numberOfRanks | *System.Int32*<br>Number of <a href="#mate.core.abstractions.ranks">Mate.Core.Abstractions.Ranks</a>. A negative number indicates a change in sense. |

#### Returns

Destination square.


## Setup

Provide extension methods for setting up new pieces on the <a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>.

### AddPiece(chess, square, piece)

Places an existing piece at a given square, according to the given chess rules.

| Name | Description |
| ---- | ----------- |
| chess | *Mate.Core.Abstractions.Chess*<br>The <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a> game rules. |
| square | *Mate.Core.Abstractions.Square*<br>A given <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>. |
| piece | *Mate.Core.Abstractions.IPiece*<br>A given <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a> instance. |

#### Returns

 if the piece was properly placed. Otherwise, .

### AddPiece\`\`1(board, square, color)

Add a new TPiece of a given color to a given square.

| Name | Description |
| ---- | ----------- |
| board | *Mate.Core.Elements.Board*<br>A <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a><a href="#mate.core.elements.board">Mate.Core.Elements.Board</a>. |
| square | *Mate.Core.Abstractions.Square*<br>A given <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>. |
| color | *System.Boolean*<br> if TPiece is white.  otherwise. |

#### Type Parameters

- TPiece - TPiece must inherited from <a href="#mate.core.abstractions.piece">Mate.Core.Abstractions.Piece</a>.

#### Returns

 if a new TPiece was properly created.

### Copy(board, position)

Copies the give position to board.

| Name | Description |
| ---- | ----------- |
| board | *Mate.Core.Elements.Board*<br> |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br> |

### RemovePiece(chess, square, piece)

Removes piece from the given square, according to the given chess rules.

| Name | Description |
| ---- | ----------- |
| chess | *Mate.Core.Abstractions.Chess*<br>The <a href="#mate.core.abstractions.chess">Mate.Core.Abstractions.Chess</a> game rules. |
| square | *Mate.Core.Abstractions.Square*<br>A given <a href="#mate.core.abstractions.square">Mate.Core.Abstractions.Square</a>. |
| piece | *Mate.Core.Abstractions.IPiece@*<br>A given <a href="#mate.core.abstractions.ipiece">Mate.Core.Abstractions.IPiece</a> instance. |

#### Returns

 if the piece was properly removed. Otherwise, .


## Castling

Provides extension methods for castling, both king and queen side.

### Castles(king, position, moveEntries)

Return available castling options for king, given a position and moveEntries.

| Name | Description |
| ---- | ----------- |
| king | *Mate.Core.Abstractions.IPiece*<br>Must be <a href="#mate.core.elements.pieces.king">Mate.Core.Elements.Pieces.King</a>. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |
| moveEntries | *System.Collections.Generic.IReadOnlyCollection{Mate.Core.Abstractions.MoveEntry}*<br>A read-only <a href="#mate.core.abstractions.moveentry">Mate.Core.Abstractions.MoveEntry</a> collection of previously proccessed moves. |

#### Returns




## PawnPassant

Provides extension methods for special <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a>'s En Passant logic.

### EnPassant(piece, position, moveEntries)

<a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a>'s En Passant move.

| Name | Description |
| ---- | ----------- |
| piece | *Mate.Core.Abstractions.IPiece*<br>Must inherit from <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a>. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |
| moveEntries | *System.Collections.Generic.IReadOnlyCollection{Mate.Core.Abstractions.MoveEntry}*<br>A read-only <a href="#mate.core.abstractions.moveentry">Mate.Core.Abstractions.MoveEntry</a> collection of previously proccessed moves. |

#### Returns




## PawnRush

Provides extension methods for <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a> first move.

### PawnFirstMove(piece, position)

<a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a>'s first move is doubled.

| Name | Description |
| ---- | ----------- |
| piece | *Mate.Core.Abstractions.IPiece*<br>Must inherit from <a href="#mate.core.elements.pieces.pawn">Mate.Core.Elements.Pieces.Pawn</a>. |
| position | *System.Collections.Generic.IReadOnlyDictionary{Mate.Core.Abstractions.Square,Mate.Core.Abstractions.IPiece}*<br>A given <a href="#mate.core.elements.board.position">Mate.Core.Elements.Board.Position</a>. |

#### Returns


