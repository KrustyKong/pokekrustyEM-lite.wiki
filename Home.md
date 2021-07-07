Welcome to the pokekrustyEM-lite wiki!


***

iv's on status screen:
(src\pokemon_summary_screen.c)
hella useful so you dont have to go into a save editor to check iv's.
https://www.pokecommunity.com/showpost.php?p=10161688&postcount=77



`// show IVs/EVs/stats on button presses
else if (gMain.newKeys & R_BUTTON)
{
    if (sMonSummaryScreen->currPageIndex == PSS_PAGE_SKILLS)
    {
        BufferIvOrEvStats(0);
    }
}
else if (gMain.newKeys & L_BUTTON)
{
    if (sMonSummaryScreen->currPageIndex == PSS_PAGE_SKILLS)
    {
        BufferIvOrEvStats(1);
    }
}
else if (gMain.newKeys & START_BUTTON)
{
    if (sMonSummaryScreen->currPageIndex == PSS_PAGE_SKILLS)
    {
        BufferIvOrEvStats(2);
    }
}`

***

inherting IV's via item (destiny knot in later gens):
https://www.pokecommunity.com/showpost.php?p=10161151

standardized exp share in pokekrustyEM-lite/src/battle_script_commands.c
since grinding in this game is a pain and its easier to clone rare candies 


***
making all moves deletalbe (fuck hm's)
https://www.pokecommunity.com/showpost.php?p=10232764&postcount=185