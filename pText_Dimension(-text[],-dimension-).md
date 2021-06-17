Syntax: pText_Dimension( text[], dimension )

1. text1[] : first String
1. dimension : An integer to put in between [ and ]

The example is indicate where the playerid is 3


Example:


    new name[MAX_PLAYER_NAME+1];
    GetPlayerName(playerid,name,sizeof(name));

    SendClientMessage(playerid,0xFFFFF, pText_Dimension( "Your id is ", playerid) );

    return 1;


Output:

Your id is [3]