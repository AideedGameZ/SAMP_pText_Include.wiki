Syntax: SetText_2( text1[], text2[] )

1. text1[] : first text
1. text2[] : second text


Example:


    new name[MAX_PLAYER_NAME+1];
    GetPlayerName(playerid,name,sizeof(name));

    SendClientMessage(playerid,0xFFFFF, SetText_2( name, " has joined the server") );

    return 1;


Output:

_Player Name_ has joined the server