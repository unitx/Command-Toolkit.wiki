This addon has a powerful and complex command engine so because of this, in this addon I have made a few core changes. One of the main ones is that several vanilla commands do not work with my system because they have been integrated into other commands/systems or are redundant. With that change, this addon adds a pile of new commands some of the most powerful commands that you have ever used. However, make sure to look over the syntax, almost every command has syntax changes or new features.

***
### particle
Creates an particle in the world.<br /> 
**Syntax:** <br />
`/scriptevent unitx:particle <particleName: string> <position: x y z> [<particleOptions>]` Spawns a particle. <br />
`/scriptevent unitx:particle <particleName: string> <position: x y z> <delta: x y z> <count: number> [<particleOptions>]` Spawns a particle field. <br />

***
### time
Changes or queries time.<br /> 
**Syntax:** <br />
`/scriptevent unitx:time query <time: timeType>` Querys all kinds of time data. <br />
`timeType:` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`gametime` The age of the world in ticks. <br />
&nbsp;&nbsp;&nbsp;&nbsp;`daytime` The current time of day in ticks. <br />
&nbsp;&nbsp;&nbsp;&nbsp;`day` The current age of the world in days. <br />
&nbsp;&nbsp;&nbsp;&nbsp;`moonphase` The current moon phase. <br />
&nbsp;&nbsp;&nbsp;&nbsp;`currenttick` The real age of the world in ticks. <br />
&nbsp;&nbsp;&nbsp;&nbsp;`realtime_sec|realtime_min|realtime_hour|realtime_day|realtime_month|realtime_dayofmonth|realtime_year` The real world time of server host. <br /> 
`/scriptevent unitx:time set <amount: int>` Sets the time of day in ticks 0-24000. <br />
`/scriptevent unitx:time set <time: cycleType>` Sets the time of day to a certain cycle. <br />
`cycleType:` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`day` Changes the time of day to 1000.<br />
&nbsp;&nbsp;&nbsp;&nbsp;`noon` Changes the time of day to 6000.<br />
&nbsp;&nbsp;&nbsp;&nbsp;`sunset` Changes the time of day to 12000.<br />
&nbsp;&nbsp;&nbsp;&nbsp;`night` Changes the time of day to 13000.<br />
&nbsp;&nbsp;&nbsp;&nbsp;`midnight` Changes the time of day to 18000.<br />
&nbsp;&nbsp;&nbsp;&nbsp;`sunrise` Changes the time of day to 23000.<br />
`/scriptevent unitx:time set gametime <amount: int>` Sets the world time in ticks 0-24000. <br />



