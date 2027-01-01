# K3: 100 W on 27 MHz

Edit one line in each of the two MCU files (05.67 and 05.67b) for 100 watts on 27 MHz. 
Verified on a K3

**hmcu0567.hex, line 4115**

```
stock :10010000E6F01BE00101DFBD07D0DF50180815E263
patched :10010000E6F01BE0010119D007D0DF50180815E216
```

**hmcu0567b.hex, line 4115**

```
stock :100100001BE00101DFBD07D0DF50180815E21C0E0F
patched :100100001BE0010119D007D0DF50180815E21C0EC2
```

## Why 100 W

On 25–28 MHz the stock firmware limits you to 12 W by showing `BND_END`. The two edited bytes
(`DF BD` → `19 D0`) replace the check that enforces this with a direct jump, so
`BND_END` is never applied with power
settings >12 W @ 25-27999 MHz. The power hardware is untouched. The K3 then gives
its normal maximum: 100 W with the KPA3 board fitted. Nothing else in the file
changes.

## Run it

Put the modified files `hmcu0567 and hmcu0567b`
in the K3 Utility firmware folder.

Load the edited files with K3 Utility as a 
normal MCU update.

To go back, load the unmodified files. 


## Warning

Checked on one radio only. Output quality and power reading accuracy were not
measured. 11 m rules differ by country. Check the law where you are before you transmit.
You flash modified firmware at your own risk.
