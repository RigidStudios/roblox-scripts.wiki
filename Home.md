### Notes

```lua
--Variable = Piece of information 
    myVar = game.workspace.part --Variable name can be almost anything except built in functions, and can't start with a number
    local myVar = game.workspace.part --Variables can also be declared as local if they don't need usage in multiple scripts.

--Bolean value = only a true or false value. 
    game.workspace.Part.Anchored = false

--Printing = says something in output, a.k.a. Console.
    print("Hello world!")
    print(myVar) --Can also print values inside variables!
    print(myVar + 1) --Supports Mathematical Operations

--Output = A place to check for bugs, used to see printing commands or mistakes.
--To access: View > Output

--String = A piece of information whithheld in a "" or ("")
    local Lol = ("Hello") or "Hello"

--Integer = A number value, identified by 

--Vector.3 = Used to edit values that uses 3 values.
    game.workspace.Part.Position = Vector3.new( 10,13, 40)
                                                     x, y, z
--Enum = Shows list of (perperties)
    game.workspace.Part.Material = Enum.Material.Neon 
```
