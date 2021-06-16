# pText Wikipedia



# SetText( text[] );

text[] : text to write anything

For example:

    new name[MAX_PLAYER_NAME+1];
    GetPlayerName(playerid,name,sizeof(name));

    SendClientMessage(playerid,0xFFFF, SetText(name) );

    return 1;