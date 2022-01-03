## No Clear command (noclear, nc)
The `noclear` or `nc` command will check for no or slow clearing equipment utilizing stepped event analysis. 

### _Required Flags_
There is one required flag to run the command, you must provide a input file (`*.olr`) using the `--file` or `-f`.

#### `-f, --file`
Provide the input file in `*.olr` format.

### _Filter Flags_
Filter flags provide means for filtering the buses which bus fault simulations are performed on. 

#### `-a, --area`
#### `-z, --zone`
The `--area` and `--zone` zone flags are straight forward and will only run bus faults on buses with matching area and/or zone numbers. 

#### `--vmin`
#### `--vmax`
The `--vmin` and `--vmax` will only run bus faults on buses with nominal bus voltage in kV that falls between these two values. `vmin <= nominalKV <= vmax`

#### `-e, --expression`
A regular expression pattern which will be matched against the bus name. Only buses whos name is matching the regular expression will be simulated. For more details on the supported regular expression patterns see https://pkg.go.dev/regexp/syntax.

### _Config Flags_
#### `-c, --conn`
The fault connection code to be simulated. Connection codes are **not** case sensitive. You may specify more than one fault connection using the `--conn` or `-c` flags. This will result in more than one fault connection being simulated per bus. For example the following `-c ABC -c AG -c BCG` will run a three line to ground, single line to ground (Phase A), and two line to ground (Phase B-C) faults.

Only one of each type may be simulated, at most four (4) fault connections can be simulated, one for each of the 3LG, 2LG, 1LG, and LL groups. **If you specify more than one connection for a specific group (e.g. `-c AG -c BG -c CG` ) it cannot be guaranteed which fault connection will be simulated**.

Fault connection codes supported:
| Connection Codes | Fault Simulated   |
| ---------------  | ---------------   |
| ABC              | 3LG fault         | 
| BCG, CBG         | 2LG fault (B-C)   | 
| CAG, ACG         | 2LG fault (C-A)   | 
| ABG, BAG         | 2LG fault (A-B)   | 
| AG               | 1LG fault (A-Gnd) | 
| BG               | 1LG fault (B-Gnd) | 
| CG               | 1LG fault (C-Gnd) | 
| BC, CB           | LL fault (B-C)    | 
| CA, AC           | LL fault (C-A)    | 
| AB, BA           | LL fault (A-B)    | 

*3LG = 3 Line-Ground, 2LG = 2 Line-Ground, 1LG = 1 Line-Ground, LL = Line-Line*


#### `-F, --format`
Specify the output format, currently only supports `csv` value. If `csv` is specified output to the terminal or files will be in csv format. Default is tab delimited output for human readability.  

#### `-o, --output`
Specify the output file. If the filename extension ends in ".csv" the output will automatically be csv formatted overriding the `-F`, `--format` flag if set.

#### `-r, --resistance`
Fault resistance in Ohms. 

#### `-x, --reactance`
Fault reactance in Ohms.

#### `--cleared-threshold`
Threshold for fault to be considered cleared, default of 1.0 Amps.

#### `--slow-threshold`
Threshold for fault clearing to be flagged as *slow*, default 3.0s. The cleared time is defined as the time which the total fault current falls below the `--cleared-threshold`.

### Examples
Examples are provided for illustrative purposes, refer to the help menu using `--help` to get the most up to date information on command usage.
 
**Example:** Default noclear

The default noclear command runs a 3LG and 1LG (Phase A) on all buses 
```bash
olxcli -f SAMPLE09.OLR noclear
```
Results in: 
```
Fault Description                                                Bus Number Bus Name    Bus kV Max OpTime (s) Fault Cleared Initial Current (A) Final Current (A) Note
"Bus Fault on:          28 ARIZONA          132. kV 3LG  "       28         ARIZONA     132.00 1.92           false         3659.65             2931.57           not cleared
"Bus Fault on:          28 ARIZONA          132. kV 1LG Type=A " 28         ARIZONA     132.00 6.94           false         2890.36             1523.64           not cleared
"Bus Fault on:           2 CLAYTOR          132. kV 3LG  "       2          CLAYTOR     132.00 0.44           false         5395.45             4735.31           not cleared
"Bus Fault on:           2 CLAYTOR          132. kV 1LG Type=A " 2          CLAYTOR     132.00 6.79           false         5333.50             3004.55           not cleared
"Bus Fault on:           5 FIELDALE         132. kV 3LG  "       5          FIELDALE    132.00 0.00           false         6657.30             6657.30           not cleared
"Bus Fault on:           5 FIELDALE         132. kV 1LG Type=A " 5          FIELDALE    132.00 9.23           false         6670.71             5618.65           not cleared
"Bus Fault on:           6 NEVADA           132. kV 3LG  "       6          NEVADA      132.00 0.50           false         5791.65             4050.10           not cleared
"Bus Fault on:           6 NEVADA           132. kV 1LG Type=A " 6          NEVADA      132.00 6.79           false         5797.66             1546.71           not cleared
"Bus Fault on:          10 NEW HAMPSHR      33.  kV 3LG  "       10         NEW HAMPSHR 33.00  0.17           false         8599.81             8269.61           not cleared
"Bus Fault on:          10 NEW HAMPSHR      33.  kV 1LG Type=A " 10         NEW HAMPSHR 33.00  0.09           true          8864.15             0.00
"Bus Fault on:           7 OHIO             132. kV 3LG  "       7          OHIO        132.00 3.98           false         4286.88             4182.01           not cleared
"Bus Fault on:           7 OHIO             132. kV 1LG Type=A " 7          OHIO        132.00 7.26           false         4297.44             3193.78           not cleared
"Bus Fault on:           8 REUSENS          132. kV 3LG  "       8          REUSENS     132.00 4.54           false         5122.25             3115.31           not cleared
"Bus Fault on:           8 REUSENS          132. kV 1LG Type=A " 8          REUSENS     132.00 1.37           false         5106.25             2186.93           not cleared
"Bus Fault on:          11 ROANOKE          13.8 kV 3LG  "       11         ROANOKE     13.80  0.21           false         50997.07            50559.80          not cleared
"Bus Fault on:          11 ROANOKE          13.8 kV 1LG Type=A " 11         ROANOKE     13.80  0.33           false         47521.65            47282.02          not cleared
"Bus Fault on:           4 TENNESSEE        132. kV 3LG  "       4          TENNESSEE   132.00 2.33           false         4342.50             3648.49           not cleared
"Bus Fault on:           4 TENNESSEE        132. kV 1LG Type=A " 4          TENNESSEE   132.00 6.84           false         3690.63             2441.11           not cleared
```

**Example:** 1LG (Phase C) faults on all buses whose name ends with "E"
```bash
olxcli -f SAMPLE09.OLR nc -c cg -e E$
```
Results in: 
```
Fault Description                                                Bus Number Bus Name  Bus kV Max OpTime (s) Fault Cleared Initial Current (A) Final Current (A) Note
"Bus Fault on:           5 FIELDALE         132. kV 1LG Type=C " 5          FIELDALE  132.00 9.23           false         6670.71             5618.65           not cleared
"Bus Fault on:          11 ROANOKE          13.8 kV 1LG Type=C " 11         ROANOKE   13.80  0.33           false         47521.65            47282.02          not cleared
"Bus Fault on:           4 TENNESSEE        132. kV 1LG Type=C " 4          TENNESSEE 132.00 6.84           false         3690.63             2441.11           not cleared
```

**Example:** Output results to csv file
```bash
olxcli -f SAMPLE09.OLR nc -c cg -e E$ -o results.csv
```
