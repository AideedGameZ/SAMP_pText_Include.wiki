Syntax: pText( text[] );

text[] : text to write anything

For example:

    new name[MAX_PLAYER_NAME+1];
    GetPlayerName(playerid,name,sizeof(name));

    SendClientMessage(playerid,0xFFFF, pText(name) );

    return 1;


Output:
_Player Name_