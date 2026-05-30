# dat_rforce
SOL 101
CEND
ECHO=NONE
  DISPLACEMENT = ALL
  STRESS=ALL
  SPCFORCES=ALL
SUBCASE       1
  SUBTITLE  = 1g_down_-ve_grav_dir
  SPC =        100
  LOAD =       200
BEGIN BULK
include 'include\add your file name here.bdf'
PARAM,AUTOSPC,NO      
PARAM,MAXRATIO,1.0+8   
PARAM,POST,-1  
PARAM, GRDPNT, 0
PARAM, RFORSET, 1000
$
include 'include\add your file name here.bdf'
$
SPCADD,100,1
$2345678$2345678$2345678$2345678$2345678$2345678$2345678$2345678$2345678$2345678
LOAD    200     1.0     1.0     11      1.0     12      1.0     2
        1.0      3      1.0     4       1.0     5       1.0     6
GRAV,11,0,9810.0, 0.0, -1.0, 0.0
$2345678$2345678$2345678$2345678$2345678$2345678$2345678$2345678
RFORCE        12   56634       0   0.333     0.0     1.0     0.0
$
ENDDATA
