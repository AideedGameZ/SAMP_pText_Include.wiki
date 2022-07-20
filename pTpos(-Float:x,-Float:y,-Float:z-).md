Syntax: pTpos( Float:x, Float:y, Float:z )

x : float position
y : float position
z : float position

```
new Float:x, Float:y, Float:z;
GetPlayerPos(playerid,x,y,z);

print( pTT( pN(playerid), " is at " ) );// Let say the player name is James

print( pTpos(x,y,z) );
```

Output:
```
James is at
5.35239025, 32.3592052, 2.3583902
```