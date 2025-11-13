Usage: rkf [options]

Note: whenever the word "toggle" is mentioned, it will reverse the boolean value stored in config.conf

## Shorthand args
| Arg | Explanation |
|-----|-------------|
-m | Use the Monstercat scheme
-n | Use the NCS scheme
-e | Toggle usage of VNF discord emojis for genres 
-r | Use the last saved file and continue editing it
-s | Toggle separators (-=-= :emoji: =-=-)
-k | Toggle charcount display after execution
-a | Toggle average (### Average monthly score: X/10)
-t | Get from TSV files (MUST USE WITH --et/expresstitle)
-2 | 2 columns copied (Artists, Songs)
-3 | 3 columns copied (Genre, Artists, Songs)<br> if neither 2 or 3 are selected, it'll default to full document lines.
-d | Toggle display after execution
-c | Toggle copy result after finished
-w | Sets you to Windows (WSL) mode (but rkf already auto-detects if you are on windows, only use if you are experiencing issues)


## Double dash args
| Arg(s)| Explanation |
|-----|-------------|
--title "yourtext"<br>--ti| Set a title in this pattern: "Ranking (scheme) (yourtext)"
--subtitle "yourtext"<br>--sb | Set a subtitle
--fulltitle "yourtext"<br>--ft<br>--full | Set a title in this pattern: "(yourtext)"
--expresstitle YYMM<br>--et<br>--yymm | Set a title in this pattern: "Ranking (scheme) (MM converted to month) 20(YY)"
--tet | Express title + TSV import
--updatedb<br>--dbupd<br>--db | Update db of (scheme) (must have the whole spreadsheet selected in clipboard, and must be called with -n or -m)
-h, --help | Show help
--last | Shows last output
--err | Shows last error
--cperr | Copies last error
--cplast | Copies last output
--mcatalog<br>--mcatsh | Copies MCatalog spreadsheet URL
--monstercatplaylist<br>--mcatplaylist<br>--mcatpl | Copies Monstercat Youtube playlist URL
--ncsinfo<br>--ncssh | Copies NCS Info spreadsheet URL
--ncsplaylist<br>--ncspl | Copies NCS Youtube playlist URL
--changelog | Display changelogs

## Example
```bash
rkf -mt --et 1510 --sb "i absolutely love this month"
```
rank all Monstercat songs `-m` from local files `-t` with an expresstitle `--et` of 1510 (YY/MM format of October 2015) and with a sub-title text `--sb`