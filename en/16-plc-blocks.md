# 16. PLC blocks

[← Overview](README.md) · [Deutsch](../de/16-plc-bausteine.md) · [PLC guide](15-plc.md)

All 170 blocks of the PLC, by the groups of the palette. **Tile** means: the block can appear as a tile on the display. ⚙ means: it has a settings window of its own (gear). The editor shows the same short help as a tooltip, together with the meaning of every pin.

## Logic

| Block | Tile | What it does |
|---|---|---|
| **AND** |  | Q = 1 when all inputs are 1 |
| **Binary decoder** |  | Bits of V: B0 is the lowest bit (130 gives B1 and B7) |
| **Binary encoder** |  | V from the bits B0 … B15, B0 is the lowest bit |
| **Exclusive OR** |  | Q = 1 when exactly one input is 1 |
| **NOT** |  | Q = inverted input |
| **OR** |  | Q = 1 when at least one input is 1 |

## Memory and edges

| Block | Tile | What it does |
|---|---|---|
| **Edge detection** |  | Pulse of PD at every change of I (P), at the rising (ON) and at the falling one (OFF) |
| **Falling edge** |  | Q = 1 for one cycle when CLK changes from 1 to 0 |
| **Reset/set (reset wins)** |  | S sets, R1 resets the output; R1 has priority |
| **Rising edge** |  | Q = 1 for one cycle when CLK changes from 0 to 1 |
| **Sequencer** |  | TRG switches to the next of the outputs Q1 … QMAX, a change of P selects one (0 = all off), R selects DV, DIS locks TRG and P; SEL = output on |
| **Set/reset (set wins)** |  | S1 sets, R resets the output; S1 has priority |
| **Shift register** |  | Shift register of 32 bits: every pulse at TRG shifts it (DIR 0 up, 1 down) and stores D; Q = bit RB (1 … 32) |

## Timers

| Block | Tile | What it does |
|---|---|---|
| **Long click** |  | Length of a press at TRG: up to TI Q1, up to 2·TI Q2, up to 3·TI Q3, longer Q4 (at once); each a pulse of D, V = value V1 … V4 of the last one, R sets V to 0 |
| **Monoflop** |  | Every rising edge at TRG gives a pulse of D at Q (a new edge starts it again); OFF ends it |
| **Multi click** |  | Number of presses at TRG with at most TMC between them: C1 … C4 give a pulse of ON, V = value V1 … V4 of the last one |
| **Off delay** |  | Off delay: Q stays 1 for the time PT after IN has become 0 |
| **On delay** |  | On delay: Q becomes 1 when IN is 1 for the time PT |
| **On/off delay** |  | Q follows TRG, on after DON and off after DOFF; OFF switches off at once |
| **Pulse** |  | Pulse: Q is 1 for the time PT after IN has become 1 |
| **Pulse delay** |  | A rising edge at TRG gives a pulse of DP after the delay DD |
| **Pulse generator** |  | Pulses all the time: DON on, DOFF off (at least 100 ms each); INV inverts, OFF stops |
| **Random generator** |  | Q follows EN after a random time: on after up to SON, off after up to SOFF |
| **Retentive on delay** |  | A pulse at TRG switches Q on after DON; only OFF switches it off again |
| **Wiping relay** |  | A rising edge at TRG gives N pulses at Q, each DON on and DOFF off |

## Counters

| Block | Tile | What it does |
|---|---|---|
| **Down counter** |  | Counts down with every change of CD from 0 to 1; Q = 1 at 0, LD loads the value PV |
| **Up counter** |  | Counts up with every change of CU from 0 to 1; Q = 1 from the value PV, R sets to 0 |
| **Up/down counter** |  | Counts the pulses at CNT up (DIR 1: down); Q on from VON, off at VOFF; R sets V to SV |

## Comparison

| Block | Tile | What it does |
|---|---|---|
| **Equal** |  | Q = 1 when both values are equal |
| **Greater or equal** |  | Q = 1 when IN1 is greater than or equal to IN2 |
| **Greater than** |  | Q = 1 when IN1 is greater than IN2 |
| **Less or equal** |  | Q = 1 when IN1 is less than or equal to IN2 |
| **Less than** |  | Q = 1 when IN1 is less than IN2 |
| **Not equal** |  | Q = 1 when the values differ |

## Calculation

| Block | Tile | What it does |
|---|---|---|
| **Add 4** |  | IN1 + IN2 + IN3 + IN4 |
| **Addition** |  | IN1 + IN2 |
| **Average** |  | Average of the inputs; IN3 and IN4 only when they are connected or set |
| **Division** |  | IN1 ÷ IN2; division by 0 gives 0 |
| **Formula** ⚙ |  | Formula of the settings with I1 … I4 (+ − * / ^, comparisons, IF, MIN, MAX, ABS, SQRT, SIN …); E = 1 when the result is not a number |
| **Limit** |  | Limits IN to the range from MN to MX |
| **Maximum** |  | The larger of the two values |
| **Min/max with reset** |  | Smallest and largest V since the start or the last R |
| **Minimum** |  | The smaller of the two values |
| **Minimum/maximum** |  | Smallest and largest of the inputs; IN3 and IN4 only when they are connected or set |
| **Modulo** |  | Remainder of IN1 ÷ IN2: INT of the whole numbers, DEC of the decimal numbers |
| **Moving average** |  | Takes V every C and averages the last N values (at most 1000); R: AVG = V |
| **Multiplication** |  | IN1 × IN2 |
| **Subtraction** |  | IN1 − IN2 |
| **Whole number** |  | Cuts the decimals of V off; RO = 1 rounds |

## Transfer value

| Block | Tile | What it does |
|---|---|---|
| **Selection 2 to 1** |  | G = 0 passes on IN0, G = 1 passes on IN1 |
| **Transfer value** |  | Passes the value on |

## Control

| Block | Tile | What it does |
|---|---|---|
| **Hysteresis** |  | Two-point control: Q = 1 from IN ≥ ON, Q = 0 from IN ≤ OFF, in between Q stays; ON below OFF reverses it (heating: on below ON) |
| **PI controller** |  | PI controller: Y from the difference of SP (set point) and PV (actual value), KP gain, TN reset time (0 = P only), Y limited to MIN…MAX; REVERSE for cooling; EN = 0 gives MIN and clears the I part |
| **PID controller** |  | PID controller: every ST CO = KP·e + KI·Σe·Δt + KD·Δe/Δt with e = SP − PV (only when /e/ ≥ TH), limited to MIN … MAX; AUTO 0 gives MV, OFF 0 |
| **Ramp** |  | V moves by STS every 100 ms towards L1 (SEL 0) or L2 (SEL 1); STOP sets SV, OFF 0 |
| **Three-point controller** |  | Three-point controller: Q1 while PV is below SP1, Q2 while it is above SP2 |
| **Two-point controller** |  | Two-point controller: on at PV ≤ SP − HYS/2, off at PV ≥ SP + HYS/2; INV the other way round (cooling) |

## Lighting

| Block | Tile | What it does |
|---|---|---|
| **Central lighting** ⚙ | ✓ | Central lighting with a tile: all on / all off for the lighting controllers chosen as members |
| **Constant light** |  | Constant light: while ACT is 1, LC is corrected by STS once a second when BR differs by more than HYS % from TARGET; SET sets LC, OFF 0 |
| **Dimmer** ⚙ | ✓ | Dimmer with a tile: AQ = brightness 0–100; ON sets ONV (0 = the last value), OFF sets 0; MIN/MAX limit the value |
| **Lighting controller** ⚙ | ✓ | Lighting controller with a tile: up to 18 light circuits AQ1 … AQn as on/off, dimmer or smart actuator (RGBW, tunable white with fading); moods set the circuits, presence/motion switch moods on when it is dark; ON = all on (mood 99), OFF = off (held: locked), NEXT/PREV = next/previous mood (double click: off), BUZ = alarm clock, DISPC = inputs off, RTD = default settings, LC<n> = circuit inputs (long: dimming), T<no.> = mood inputs (double click: off, long: mixing); circuits, moods and settings in the dialog (double click) |
| **Stairway light switch** ⚙ | ✓ | Staircase light with a tile: TRG switches on for the time T (again: restarts), ON for good, OFF switches off; WARN = 1 during the last TW, the light goes off for 0.5 s when it begins |

## Shading

| Block | Tile | What it does |
|---|---|---|
| **Automatic shading** ⚙ | ✓ | Shading with a tile: QUP/QDN drive the motor, POS = position 0 (up) … 1 (down) from the run times TUP/TDN; UP/DN move fully (always the whole run time), again or STOP stops; TGL stops or drives to the other end, POSV (0 … 1) drives to a position, WIND = wind alarm: up and locked; 0.5 s pause before the other direction |
| **Central gate** ⚙ | ✓ | Central gate with a tile: open, close and stop for the gates chosen as members |
| **Central shading** ⚙ | ✓ | Central shading with a tile: up, down and stop for the shading blocks chosen as members |
| **Central window** ⚙ | ✓ | Central window with a tile: open, close and stop for the windows chosen as members |
| **Gate** ⚙ | ✓ | Gate with a tile: QO/QC drive the motor, POS = position 0 (closed) … 1 (open) from the run times TO/TC; OPEN/CLOSE move, again or STOP stops; PO/PC prevent opening/closing; PP = partial opening in %; TGL stops or drives to the other end; MOVING = in motion, LAMP = warning lamp 1 s on / 1 s off |
| **Roof window shading** ⚙ | ✓ | Roof window shading with a tile: OP/CL drive the motor, QPOS = position 0 (open) … 1 (closed) from the run times OPD/CLD; TG toggles open/stop/close, PO/PC drive fully (held longer than 3 s: until released), CO/CC drive fully (again: stop), POS (%) drives to a position; DWC (window open) opens and locks, WA (wind) drives to the wind position WAP (0 open, 1 closed, 2 closed unless DWC) and locks, WDS shows both; OFF stops and locks; DISPC disables the inputs |
| **Window** ⚙ | ✓ | Motorised window with a tile: QO/QC drive the motor, POS = position 0 (closed) … 1 (open) from the run times TO/TC; OPEN/CLOSE move, again or STOP stops; LOCK (weather protection) closes the window and keeps it closed; POSV (0 … 1) drives to a position, TGL stops or drives to the other end; 0.5 s pause before the other direction |

## Operation

| Block | Tile | What it does |
|---|---|---|
| **Bus button** |  | TGL switches over, ON on, OFF off; a change of S takes the state of the actor over |
| **Comfort switch** |  | A short press at TGL switches on for DON or off again, a press of TLC or ON for good; TW before the end Q goes off for DW as a warning |
| **On/off buttons** |  | SON switches on, SOFF and OFF switch off; DIS locks the buttons |
| **One-button dimmer** |  | One-button dimmer: a short press switches between 0 and the last value (LV: MAXD), held PLUS dims up, MINUS down, TGL alternately (DM: turns at the limits); SET sets D, S = D > 0 |
| **Push button** ⚙ | ✓ | Push button with a tile: Q = 1 while pressed or for DON ms after a press of the tile or TRG (DON 0: while TRG is on), P = 1 for one cycle per press |
| **Radio buttons** ⚙ | ✓ | Radio buttons with a tile: one of the outputs Q1 … QN is on, AQ = its number (0 = all off); NEXT/PREV step on, RESET switches all off, SEL selects an output when it changes; ALLOFF = 0 is part of the cycle |
| **Selection button** |  | PLUS adds STS (after VMAX again VMIN), held it repeats every RR; a change of VAL sets the value, OFF sets VDEF |
| **Selection button +/-** |  | Like the selection button with MINUS for down (below VMIN again VMAX) |
| **Slider** ⚙ | ✓ | Slider on a tile: AQ = value set on the display, limited to MIN … MAX |
| **Step selection** |  | At most one of Q1 … Q16 is on: Ii selects output i, PLUS/MINUS the next/previous up to MAX (0 = all off, skipped with SK0), a change of SEL selects one, OFF switches all off |
| **Switch** ⚙ | ✓ | Switch with a tile: ON and OFF switch, TGL toggles (each on 0 → 1, OFF wins); Q = state |
| **Switch as button** |  | Switch as a button: every change of TRG gives a pulse of DON at Q, the rising one also at QON, the falling one at QOFF |
| **Value selection** ⚙ | ✓ | Value selector on a tile: AQ = value set with + and −, limited to MIN … MAX |

## Display values

| Block | Tile | What it does |
|---|---|---|
| **Display analog value** ⚙ | ✓ | Shows the value IN on a tile |
| **Display digital value** ⚙ | ✓ | Shows the state IN on a tile, with own texts and colours |
| **Mail generator** ⚙ | ✓ | Mail generator with a tile: a rising edge at TR sends a mail after TD ms (again every TU s while TR stays on, 0 = once) over the SMTP server of the display settings; recipient (several separated by ;), subject and text are set in the properties, <v1> … <v8> are replaced by the values V1 … V8; at most the set number of mails per hour; QS = the last mail was sent |
| **Operating hours counter** ⚙ | ✓ | Operating hours counter with a tile: counts while IN = 1; Q = 1 when the maintenance interval MI is exceeded, RST confirms the maintenance; TOTAL = operating time |
| **Ping** ⚙ | ✓ | Ping with a tile: ONLINE while the address answers; the display pings every PI s, after no answer every TD s, ONLINE goes off after N pings without an answer; OFF switches it off |
| **Status monitor** ⚙ | ✓ | Status monitor with a tile: counts the connected inputs S1 … S8 whose value is that of one of the states at CS1 … CS10 (in the order of the states), the others at CSR; TXLC = name and state of the input that changed last; the tile shows the state with the highest priority |
| **Text status** ⚙ | ✓ | Shows a text depending on the number IN on a tile |

## Climate

| Block | Tile | What it does |
|---|---|---|
| **Air conditioner control** ⚙ | ✓ | Air conditioner control with a tile: TG toggles, ON switches on, OFF off (held: locked); TT, MODE (1 auto, 2 heating, 3 cooling, 4 drying, 5 fan), FAN (0 off … 7 very high) and ADIR (1 auto … 8) act when they change, the display sets them too; the target stays within MINT … MAXT; DWC (window open) and LS (load shedding) pause, the falling edge of PT pauses for PTD s; SM gives the silent fan speed; STATUS = running; on, target and mode are retained |
| **Central fan coil** ⚙ | ✓ | Central fan coil with a tile: D1 … D8 = QMODE of the fan coils; heating H when more than SOTH % of the connected ones demand heating, cooling C above SOTC %; MODE 0 off, 1 auto, 2 heating only, 3 cooling only; outdoors TO no heating above LIMH, no cooling below LIMC (AVMODE 0 none, 1 heating, 2 cooling, 3 both); minimum runtimes MINHRT/MINCRT min; PIPES 4 heating and cooling together, 2 one of them with the switching valve SV and the valve delay VD s; QHA/QCA = H/C confirmed by HAC/CAC for HA/CA of the fan coils; OFF switches all off |
| **Dew point** |  | Dew point from the temperature T and the relative humidity H (Magnus), plus O |
| **Fan coil** ⚙ | ✓ | Fan coil with a tile: MODE 0 off, 1 auto (heating below the target TT, cooling above, from the room temperature TC), 2 heating only, 3 cooling only, 4 ventilation; the demand starts at any deviation and ends past the target; HA/CA (if connected) allow heating/cooling; the fan speed QFAN (FANS = step of STEPS) follows the PI controller (KP, KI) up to FMAX and changes at most 20 % per minute, FAN ≥ 0 sets it, BM gives 100 %, SM at most SILENT %; H/C/HC = 10 while heating/cooling; DWC, OFF and the pause PT (PTD s) switch everything off; S = valve or fan on |
| **Fan coil with fresh air** ⚙ | ✓ | Fan coil with fresh air and a tile: like the fan coil, and above the CO2 limit CO2T ppm (bad air quality) the fan follows its own PI controller (CKP, CKI per 100 ppm), with a heating or cooling demand the valve then follows the temperature (VKP, VKI), without one it ventilates |
| **Flow temperature calculator** ⚙ | ✓ | Flow temperature calculator with a tile: for each connected room (TTn target, TAn actual, Vn valve %, UPn heating-up phase) the target corrected by G × deviation and I in the heating-up phase gives a flow temperature from the heating curve (slope S, shift N) at the outdoor temperature TO; AQF = the highest (MODE 1 cooling: the lowest) within MIN … MAX, without demand MIN (cooling MAX); IB boosts to MAX (cooling MIN), ST stops; AQB = AQF ± B; QP = a valve above STR % (with TB: the buffer has reached AQB); AQT/ROOM = target and number of the deciding room, AQR = sum of the deviations, AQL = mean valve opening, AQI = increase, QE = MIN above MAX |
| **Heating and cooling control** ⚙ | ✓ | Heating and cooling control with a tile: the mean valve opening of the connected rooms for heating (VH1 … VH8) or cooling (VC1 … VC8) must exceed SOT % to start; MODE −1 off, 0 automatic (the higher demand), 1 heating only, 2 cooling only; heating not above LIMH, cooling not below LIMC outdoors (TO, if connected); the mode is kept for MINHR min, after the end H/C stay off for 3 min; stage 2 H2/C2 after TT2S min (B: at once, in heating also QAH); QF runs with the cooling, F and FOD s after the end; MH heats by hand; OFF switches all off; QMODE 0 off, 1 heating, 2 cooling |
| **Heating curve** |  | Flow temperature from the room target TT and the outdoor temperature CT with slope S and offset O, limited to MINFT … MAXFT; IV = had to be limited |
| **Heating mixer** |  | Mixing valve: a PI part (KP%, KI% every ST) gives the position from TT − TC (MODE 1 for cooling); V = 0 … 10, OPEN/CLOSE drive a motor with the travel time TD; OFF: OFFM 0 keeps, 1 opens, 2 closes; ERR = more than 5° off for 10 min |
| **HVAC controller** ⚙ | ✓ | HVAC controller with a tile: MODE or the display 0 off, 1 auto (the higher mean demand of DH1 … DH8 heating and DC1 … DC8 cooling above SOT %), 2 heating only, 3 cooling only; outdoors TO no heating above MAOH, no cooling below MIOC; MINO s off before a restart; stage 2 after TT2S s, with B or while DEV exceeds DT2; TYPE 0 oil/gas/electric (W1/W2 heat, Y/Y2 cool), 1 heat pump with fossil backup (Y heats, W1/W2 in stage 2 or outside PMIH … PMAH), 2 heat pump with electric backup (Y heats, stage 2 also W1/W2); EMH gives emergency heat E; OB reversing valve (DIRV inverts), G fan with FOT s overrun, HMD humidifier below HS % in heating; mode retained |
| **Room controller** ⚙ | ✓ | Room controller with a tile: HEAT/COOL switch at the target TT ± tolerance from the actual temperature TACT; MODE of the schedule 0 eco, 1 comfort, 2 building protection; WIN = window open gives building protection after 300 s if the outdoor temperature TOUT harms heating or cooling; PRES for 30 min turns eco into comfort; operating mode, temperatures and overrides are changed on the display and retained |
| **Sauna** ⚙ | ✓ | Sauna with a tile: ON/OFF, NEXT steps active → airing → drying (heat to 70 °C, then the fan for 30 min) → off; READY = pulse when ready; HEAT keeps the bench (TBENCH, else TACT) at the target, only with the door closed and without ERR/LS; VAPOR for the vaporizer (properties) up to the humidity target; target, mode and timer from the display. Safety: off after 2 h without presence (PRES), at 139 °C and after every restart; MODE (0 off, 1 Finnish manual, 2 humidity manual, 3 Finnish 80 °C, 4 herbal 45 °C/50 %, 5 soft steam 50 °C/50 %, 6 hot air 45 °C/45 %), TT and HT set mode and targets when they change; EV = vaporizer 0–10 (full 10 % below the target), QMODE/QTT/QHT = mode and targets |
| **Solar pump** |  | Thermal solar: loads the first of N stores below its minimum, then below its maximum, when the collector TC is PON warmer (POFF while it runs); above MAXTC the pump stops (CO); M loads store SEL by hand |
| **Toilet fan** |  | Toilet fan: TGL starts or ends a session (S), P starts one and ends it FPET after P; FAN starts FSD after the start and runs FPET longer |
| **Ventilation** ⚙ | ✓ | Ventilation with a tile: SPEED in % from PMIN/AMIN (with/without presence PRES), raised to PMAX/AMAX when HUM > HMAX (until below HMAX − 3 %) or AQ > AQMAX; off below −1 °C outdoors (TOUT, frost protection); timers and speeds are set on the display; Q = fan on |

## Energy

| Block | Tile | What it does |
|---|---|---|
| **Bidirectional meter (readings)** ⚙ | ✓ | Bidirectional meter of absolute readings with the meter tile: the reading QMR1/QMR2 and today RD1/RD2 …, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; MR1 import and MR2 export readings, PF = power |
| **Bidirectional pulse meter** ⚙ | ✓ | Bidirectional pulse meter with the meter tile: the reading QMR1/QMR2 and today RD1/RD2 …, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; P1/F1 count the import, P2/F2 the export (NP pulses per unit), QPF = import − export power |
| **Energy flow monitor** ⚙ | ✓ | Energy flow monitor with a tile: GP grid (> 0 import, < 0 export), PP production, SP storage (> 0 discharging) and the loads L1 … L6 in kW, wired from the meters; the connected ones are the nodes of the tile, REST = consumption CPWR − loads; energies of the day ED export, ID import, PD production, CD consumption, SCD self consumption, CO2D = PD × CO2, YD = SCD × PRI + ED × PRE; OFF resets |
| **Energy manager** ⚙ | ✓ | Energy manager with a tile: the surplus (export −GP − O, the charging power −SP and the power of the active loads; below MINSOC % at SOC the storage keeps MAXSPWR; at most PP) goes every 10 s (RECALC: at once) to the loads of the properties in their order: a load starts when the rest reaches its switch-on power and stays while it reaches the smaller of its switch-on and rated power and for its minimum runtime; digital loads Qn = 1, analog ones Qn = kW up to the rated power; Ln = status or power of the load; the display switches loads on/off until midnight and changes the order, MinSoc and MaxSpwr; PRIO = n switches load n on; OFF switches all off |
| **Fixed value meter** ⚙ | ✓ | Fixed value meter with the meter tile: the reading QMR and today RD, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; while S is on the power PF is counted (PF per hour), MRO is added to the reading |
| **Load shedding** |  | Load shedding: above MAXP the loads L1 … L12 are locked by priority until their powers P1 … P12 cover the excess; released one at a time in reverse order; AP = free power, MAXPE = above MAXP for 30 s |
| **Meter** ⚙ | ✓ | Energy meter with a tile: counts the energy from the power P in kW (> 0 import, < 0 export) per day, week, month and year; MODE 0 one direction, 1 both directions, 2 storage with SOC in %; TOTAL/TOTALNEG in kWh |
| **Meter (reading)** ⚙ | ✓ | Meter of an absolute reading with the meter tile: the reading QMR and today RD, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; MR = reading of the physical meter (each increase is counted, a decrease restarts), PF = power |
| **Pulse meter** ⚙ | ✓ | Pulse meter with the meter tile: the reading QMR and today RD, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; P counts the pulses (NP per unit) or F a pulse frequency (Hz), the power QPF comes from the time between the pulses (after 10 s without one it falls); MRO is added to the reading |
| **PV production forecast** ⚙ | ✓ | PV production forecast with a tile: the display fetches the hourly irradiance forecast of Open-Meteo for the place of the display and the roof plane KWP, TILT, AZ (compass, 180 = south), LOSS % (sum limited to INV kW, 0 = none) every 30 min; PPWR = power now, PP = in an hour, PTD/PND = kWh of today and tomorrow, READY = a current forecast is there (without internet the last forecast stays for 6 h); OFF gives 0 |
| **Spot price optimizer** ⚙ | ✓ | Spot price optimizer with a tile: the display fetches the day-ahead prices (aWATTar) every hour; final price = (spot ct/kWh × (1 + SURCH %) + FIX) × (1 + VAT %); a rising edge at TR chooses the DEMAND cheapest hours within the next PERIOD hours (runs of at least MINRUN hours) and calculates QMIN, QMAX, AVG; O is on in those hours; four equal sections between QMIN and QMAX give VLOW, LOW, HIGH and VHIGH (VHIGH also above MAX); CV = price now, NV = next hour; OFF switches everything off |
| **Storage meter (readings)** ⚙ | ✓ | Storage meter of absolute readings with the meter tile: the reading QMR1/QMR2 and today RD1/RD2 …, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; MR1 discharge and MR2 charge readings, PF = power, SLVL = storage level in % (QSLVL) |
| **Storage pulse meter** ⚙ | ✓ | Storage pulse meter with the meter tile: the reading QMR1/QMR2 and today RD1/RD2 …, yesterday RLD, this month RM, last month RLM, this year RY, last year RLY; R resets (held: locked); retained; P1/F1 count the discharge, P2/F2 the charge (NP pulses per unit), QPF = discharge − charge power, SLVL = storage level in % (QSLVL) |

## Pool and garden

| Block | Tile | What it does |
|---|---|---|
| **Irrigation** ⚙ | ✓ | Irrigation with a tile: START (not while RAIN) waters the zones Q1 … QN one after the other with their durations, ZONE = current zone 1 … N (0 = none); STOP ends; names and durations of the zones in the properties, durations changed on the display are retained |
| **Pool** ⚙ | ✓ | Pool with a tile: PUMP filters while FILT or a cycle runs (filtering, backwash + rinse, circulating, draining with VALVE position), HEAT/COOL at the target by the temperature mode (4/5 manual: all the time), DRAIN open while draining, backwash and rinse, cover open/close with the run time TCOV, counter-current SWIM; ERR latches until confirmed on the display |

## Security

| Block | Tile | What it does |
|---|---|---|
| **Burglar alarm** ⚙ | ✓ | Burglar alarm with a tile: ARM/ARMD (with the arming delay)/DISARM, ACK confirms; when armed a new signal of M1 … M4 (motion, can be switched off on the display) or D1 … D4 starts the alarm (a door or window open at the arming too); levels silent 0 s, acoustic 20 s, visual 40 s, INTERNAL 90 s, EXTERNAL 150 s, REMOTE 300 s (or equal steps of the level delay); falls back to silent after the longest loud alarm (900 s); names of the sensors and delays in the properties |
| **Central alarm** ⚙ | ✓ | Central burglar alarm with a tile: arm, disarm and confirm for the alarms chosen as members |
| **Central presence** ⚙ | ✓ | Central presence with a tile: overview of the presence blocks chosen as members |
| **Composite window contact** |  | Composite window contact: S = 3 open, 2 tilted, 1 closed; with SECURED used 4 closed, 5 secured |
| **Door controller** ⚙ | ✓ | Door controller with the intercom tile (without camera): BELL rings QBELL for MAXB s (0 = until answered), answering on the display ends it; the display switches the named outputs O1 … O3 for 1 s; OFF switches everything off |
| **Emergency alarm** ⚙ | ✓ | Emergency alarm with a tile: TG held for TA s (4 s) calls for help, held for TC s (2 s) during the alarm confirms; A calls at once, CA confirms, OFF resets and locks; Q = alarm, AON/AOFF = pulse at the start/end, CAUSE/CC = cause of the alarm/confirmation; the display can call, confirm and deactivate for a while |
| **Fire and water alarm** ⚙ | ✓ | Fire and water alarm with a tile: a new signal of F1 … F6 (fire) or W1, W2 (water) gives the pre-alarm PRE (PAS = signal until muted), after the pre-alarm time the main alarm ALARM with HORN until muted; ACK, the display or the end of the longest main alarm (300 s) confirms; service mode and test alarm from the display |
| **Mailbox** ⚙ | ✓ | Mailbox with a tile: P/M (parcel/mail received, edge) switch the outputs QP/QM on with the pulse PON/MON, CP/CM confirm with POFF/MOFF; TXLE = time and kind of the last event; DISN switches the notifications off |
| **Presence** ⚙ | ✓ | Presence with a tile: Q while one of M1 … M4 is on and T seconds after it; LOCK or the display locks it, the display can also switch presence on for a while |
| **Smart alarm** ⚙ | ✓ | Smart alarm with a tile: when the movement in a transit room (MVT), common room (MVC) or bedroom (MVB) ends, its time TT/TC/TB (min) runs; without a new movement alarm level A1 follows, after D s A2; A triggers at once, CA confirms, OFF resets and locks; DIS (leaving) stops the detection until the next movement; CAUSE/TA = cause and time of the alarm |
| **Window and door monitor** ⚙ | ✓ | Window monitor with a tile: O1 … O8 open, T1 … T8 tilted contacts of the windows named in the properties; OPEN/TILTED/NCLOSED count them, CLOSED = all closed |

## Analog

| Block | Tile | What it does |
|---|---|---|
| **Analog comparator** |  | Q on when IN1 − IN2 is above VON, off when it is below VOFF |
| **Analog memory** |  | A rising edge at SET takes V over and holds it; OFF sets 0 |
| **Analog multiplexer 2** |  | SEL 0 passes on IN1, SEL 1 IN2; OFF gives 0 |
| **Analog multiplexer 4** |  | SEL 1 … 4 passes on IN1 … IN4, 0 or OFF gives 0 |
| **Analog scaler** |  | Straight line through (V1, SV1) and (V2, SV2): SV for V |
| **Analog step converter** |  | AQ = Vi of the row with the largest minimum Mi ≤ AI among the first N rows, otherwise DEF |
| **Analog stepper** |  | Every pulse at STEP adds STS (DIR 1: subtracts); above M again 0, below 0 M; OFF sets 0 |
| **Analog watchdog** |  | Q = 1 while V is above TU or below TL |
| **Difference trigger** |  | D > 0: Q on from T to T + D; D < 0: on above T, off below T + D; ON/OFF = pulses at the changes |
| **Pulse width modulation** |  | Pulse width: within every period P, Q is on for V/10 of it (V 0 … 10) |
| **Random value** |  | Every rising edge at TRG gives a random value MIN + k·STS up to MAX; DIS locks it |
| **Threshold switch** |  | Q on above VON and off below VOFF (VON below VOFF reverses it, equal: only at that value); ON/OFF = pulses of PD |
| **Validator** |  | Passes on only values within MIN … MAX (the last valid one stays); EN 0 freezes V, after EN the value comes after D; E = invalid value or no change within TMC |
| **Wind speed** |  | Wind speed from the frequency F × K: G = mean of 3 s (gust), AVG = mean over T, GMAX = largest gust within T, WA = G ≥ W |

## Time functions

| Block | Tile | What it does |
|---|---|---|
| **Alarm clock** ⚙ | ✓ | Alarm clock with a tile: the alarm times are created on the display and kept; Q rings at an active time on its weekdays (without weekdays once) for the ring time, snooze rings again after the snooze time; SNOOZE/STOP like the buttons, EN = 0 switches the alarm clock off |
| **Date** |  | Date as YYYYMMDD (20261224) |
| **Day** |  | Day of the month |
| **Day of the year** |  | Day of the year 1 … 366 |
| **Daylight saving time** |  | 1 during daylight saving time (European rule) |
| **Hour** |  | Hour 0 … 23 |
| **Minute** |  | Minute 0 … 59 |
| **Month** |  | Month 1 … 12 |
| **Pulse at** ⚙ | ✓ | Pulse at a time with a tile: Q = pulse of the length PD at the time TS (kind TYPE: 0 time of day, 1 yearly, 2 monthly, 3 daily, 4 hourly, 5 every minute, 6 every second, 7 at startup) or with TRG; time, kind and a one-time date can be changed on the display |
| **Sun azimuth** |  | Direction of the sun in degrees from north (90 east, 180 south, 270 west) |
| **Sun elevation** |  | Height of the sun above the horizon in degrees |
| **Sun is up** |  | 1 between sunrise and sunset |
| **Sunrise** |  | Sunrise in minutes since midnight (location of the logic; -1 = none on this day) |
| **Sunset** |  | Sunset in minutes since midnight (location of the logic; -1 = none on this day) |
| **Time of day** |  | Local time in minutes since midnight (14:35 = 875) |
| **Time valid** |  | 1 when the clock of the display is synchronised; otherwise all time values are 0 |
| **Time window** |  | Q = 1 from FROM to TO (minutes since midnight) on the weekdays WD (bit 0 = Monday … bit 6 = Sunday, 127 = every day); FROM after TO goes over midnight |
| **Timer** ⚙ | ✓ | Timer with switching times per weekday, set on the display; Q = within a switching time, AQ = its value, INVALID = 1 while the time is not synchronised (then it does not switch), HOLIDAY = 1 on a holiday (menu Holidays; switching times for holidays come before those of the weekday); ACT activates a switching time that needs it, OFF keeps the outputs off |
| **Twilight** |  | 1 in the civil twilight (sun 0 … 6° below the horizon) |
| **Weekday** |  | Weekday 1 = Monday … 7 = Sunday |
| **Year** |  | Year |

## Text

| Block | Tile | What it does |
|---|---|---|
| **Command recognition** ⚙ |  | Command recognition: reads a value from the text T with the recognition pattern (as for virtual inputs); LV = last value, OK = the last text held one |
| **Pulse by text** ⚙ |  | Pulse by text: a new text at T that contains one of up to 4 search texts (* and ? as wildcards) gives a pulse of PD at P |
| **Status** ⚙ |  | Status: the first of up to 10 rules (input I1 … I8 compared with a value) gives the text TXT and the value V, otherwise the defaults; texts and numbers can be connected |
| **Text generator** ⚙ |  | Text generator: a rising edge at TR makes the texts TXT, TXT1 … TXT4 from the inputs V1 … V8 after TD, while TR is 1 again every TU; the falling edge clears them |
| **Text input** ⚙ | ✓ | Text input with a tile: the text entered on the display is kept; AQ = its number (0 if it is none), NUM = the text is a number, CHG = 1 for one cycle after a new text |
