# Music source references

## Breaking Bread

The user identified the following resource in the chat “Locate Daily Bread song source” (chat ID `01a0c519-43c3-7c42-a680-79073fd06436`). “Daily Bread” in that discussion refers to OCP’s Breaking Bread Digital Music Library on ICR Music.

- User-provided library reference — https://www.icrmusic.org/en-us/14/page/331
- OCP song catalog example, “Here I Am, Lord” by Dan Schutte — https://www.ocp.org/en-us/songs/1523/here-i-am-lord

The earlier chat verified repertoire overlap, including “Here I Am, Lord,” “Table of Plenty,” and “One Bread, One Body.” It identified the ICR URL as a welcome page with 2027 additions and removals. The chat did not establish a single hymnal edition for every choir plan. Check the relevant edition, composer, tune, and arrangement when using Breaking Bread to identify a song or select a YouTube practice recording.

## Weekly choir plans

Use https://sites.google.com/view/stgenchoir/ for the parish’s weekly selections and PDF packets. Breaking Bread supplies repertoire reference context. Follow the weekly plan’s specified composer or arrangement when a title has several versions.

## YouTube updates

Read `docs/youtube.md` before updating practice videos. The current automatic matcher fills blank `videoId` fields and preserves existing IDs. Review existing videos explicitly when the user requests corrections against Breaking Bread, using the song’s composer and arrangement to verify each replacement. Prefer official OCP, publisher, or composer recordings when they match.

ICR Music subscription access and YouTube API access use separate credentials. Keep credential values in the ignored `.env` or GitHub Actions secrets and out of documentation, commits, and chat output.

## Recording review on December 5, 2026

The ICR welcome page loaded, but its song browser failed to load. OCP catalog entries and the current parish PDF packets supplied composer and tune evidence for this review.

- The December 6 packet identifies “Ready the Way” as Curtis Stephan and “A Voice Cries Out” as Michael Joncas. Packet reference — https://drive.google.com/file/d/1Dh-p1xD0qvP4petNuVmgASMPgfStQaTy/view
- The December 20 packet identifies M.D. Ridge’s “Come, Lord Jesus” and Bernadette Farrell’s “Bread of Life (Advent/Christmas Setting).” Keep the seasonal verses when selecting its recording. Packet reference — https://drive.google.com/file/d/1kWXWarT-JqVFPiw5boFqmEy-ezR9YqWE/view
- The Thanksgiving packet contains Pedro Rubalcava’s “Al Partir el Pan” and Steve Angrisano’s “Taste and See” as separate songs. They have separate Communion rows and videos. Packet reference — https://drive.google.com/file/d/17AnY_xOY8cejqjyeLSkpmRFv_WN9EvJj/view
- “Servant Song” by Donna Marie McGargill and “The Servant Song” by Richard Gillard are different compositions. Catalog reference — https://www.ocp.org/en-us/songs/331/servant-song
- Angrisano’s “Taste and See” uses a different setting from James E. Moore’s. Preserve the plan-specific composer when selecting or reusing videos. Catalog reference — https://choral.ocp.org/products/taste-and-see-66886
- The Christmas vigil packet contains both Gruber’s “Silent Night” and Daniel Kantor’s “Night of Silence.” Its selected choral recording includes both melodies. Packet reference — https://drive.google.com/file/d/1C436HVOYgjqIDexB5Ja_Gbh9X4rafWKR/view
- The Holy Family and January 1 packet links returned 404 during review. Their traditional tune matches use OCP recordings and catalog evidence. “Away in a Manger” uses MUELLER, as listed in OCP’s Breaking Bread outlines. Recheck against those parish packets when they become available. Reference — https://liturgy.ocp.org/en-us/outlines/1754606/print

All upcoming song rows through January 1 have videos. Five archived Mass-setting/psalm rows still need specific score verification. A scheduling note also has an empty video field.
