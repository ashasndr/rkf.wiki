## Tools
| variable=default | valid values | information  |
|----------|--------------|--------------|
edit_util="nano" | "nano", "nvim", "msedit" | can be customized to any valid command that lets you edit text
display_util="less" | "cat", "more", "bat", $edit_util | can be customized to any valid command.

## Behaviour

| variable=default | valid values | information  |
|----------|--------------|--------------|
| default_scheme="" | "" "Monstercat" "NCS" | specifies which scheme to use if you don't specify any.
default_emojis=false | false, true | if true, it will add VNF-like emojis.
default_display_after=false | false, true | if true, it will display the result at the end with display_util
default_copy=true | false, true | if true, it will copy it to the clipboard using wl-copy or xclip
default_separators=true | false, true | if true, it will add separators '-=-= :+1: =-=-' to the ranking to make it more readable
default_append_average=true | false, true | if true, it will add a ### Average monthly score: X.X/10
is_os_windows=false | false, true | if true, it will add back `\r` in the output
default_charcount=true | false, true | if true, will display character count after execution. (also adds in extra characters that discord has for emojis)

## Files

| variable=default | valid values | information |
|------------------|--------------|-------------|
output_file="rankoutput.txt" | "any" string with a valid file name | will be stored in (rkfdir)/ranks
input_file="rankinput.txt" | "any" string with a valid file name | will be stored in (rkfdir)/ranks
err_file="errors.txt" | "any" string with a valid file name | will be stored in (rkfdir)/ranks 

## Genres

Defaults:
```
declare -A GENRE_EMOJIS=(
    ["Drum & Bass|Breaks|Neurofunk|Jump-Up"]=":PinkCircle:"
    ["Future House|Techno"]=":PurpleCircle:"
    ["Phonk|Brazilian Funk|Baile"]=":TealCircle:"
    ["Jersey Club|Hip Hop|Trap"]=":GreenCircle:"
    ["Future Bass|Kawaii"]=":LavenderCircle:"
    ["Melodic Dubstep|Melodic Bass"]=":CyanCircle:"
    ["Midtempo|Glitch Hop|Moombah"]=":MintCircle:"
    ["Pop|Synthwave|Synthpop|Traditional|Funk|Disco"]=":OrangeCircle:"
    ["Rock"]=":BlackCircle:"
    ["Drumstep|Halftime"]=":RedCircle:"
    ["Electro|House"]=":YellowCircle:"
    ["Dubstep"]=":BlueCircle:"
    ["Hardcore|Trance|Garage|Electronic|Hardstyle|Chillout|Ambient|LoFi|Miscellaneous"]=":WhiteCircle:"
)

default_color=":WhiteCircle:."
```
will fallback to `default_color` if none of the patterns above match