# WIPS Patent My Folder

WIPS Patent My Folder connects the patents you’ve saved in WINTELIPS MyFolder to AI, so you can bring your own patent collections into a conversation.

View your folder names and patent counts, then retrieve the patent numbers saved in a selected folder, with no need to copy them by hand. Used together with WIPS Patent Search, those saved patents become a starting point for checking current legal status, reading claims, and analyzing trends.

Access is read-only and limited to your own folders. Folders are never created, edited, or shared. Requires a WINTELIPS account and a MyFolder MCP key.

## Connection

[WIPS Co., Ltd.](https://www.wipscorp.com/news-view?id=265) operates the MyFolder service for WINTELIPS users. The plugin connects to WIPS through the WIPSCLIP domain. Step 2 of the [WIPS setup guide for Claude (Korean)](https://mcphelp.wipsclip.co.kr/?guide=claude&product=myfolder#myfolder-address) lists the server address `https://myfoldermcp.wipsclip.co.kr/mcp`.

Enter your MyFolder MCP key and WINTELIPS credentials on the WIPS sign-in page. The plugin retrieves folder names and patent counts. To list saved patent numbers, it sends the selected folder name and page settings to the same server.
