Syntax: pText_Text( text1[], text2[] )

1. text1[] : first String
1. text2[] : second String


Example:


    new name[MAX_PLAYER_NAME+1];
    GetPlayerName(playerid,name,sizeof(name));

    SendClientMessage(playerid,0xFFFFF, pText_Text( name, " has joined the server") );

    return 1;


Output:

_Player Name_ has joined the server