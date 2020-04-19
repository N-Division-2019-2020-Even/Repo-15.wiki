## Sub-System identified

1.Wire handling unit

2.Spool handling unit

3.Angle adjusting unit

## Interface performance specifications

|Thread holding unit|Thread winding unit|Angle adjusting unit|
|-----------------|-----------------------|----------------|
|material interaction|yes|no|
|data interaction|yes|no|
|spatial interaction|yes|no|


|Thread winding unit|Thread holding unit|Angle adjusting unit|
|-----------------|-----------------------|-----------------|
|material interaction|yes|no|
|data interaction|no|yes|
|spatial interaction|yes|no|

|Angle adjusting unit|Thread winding unit|Thread holding unit|
|-----------------|-----------------------|-----------------|
|material interaction|No|no|
|data interaction|yes|no|
|spatial interaction|no|no|


|Thread holding unit|Thread winding unit|Angle adjusting unit|
|-------------------|------------------------|-------------------|
|material interaction|Thread is taken from holding unit and is tied to winding unit and is rotated by a dc motor|-|
|data interaction|when no of turns is input through encoder by user the dc motor rotates and winds the thread|-|
|spatial interaction|thread runs in only one direction|-|


|Thread winding unit|Thread holding unit|Thread Angle adjusting unit|
|-------------------------|--------------------------|--------------------------|
|material interaction|Thread|-|
|data interaction|after completion of winding thread is cut by servo motor rotating to and fro from 0 to 180 degrees|-|
|spatial interaction|Thread|-|

|Angle Adjusting unit|Thread winding unit|Thread holding unit|
|---------------------------|------------------|----------------|
|material interaction|-|-|
|data interaction|after completion of winding thread cutting takes place by servo motor which rotates from 0 to 180 degrees|-|
|spatial interaction|-|-|
 
