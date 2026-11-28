

000100*  LOCAL STORAGE DATA AREA
000101***                    **********                              ***BC100389
000102*    CHANGED VALUE FOR KENYA 88 LEVEL FROM "KE" TO "KY".         *BC100389
000103***                    **********                              ***BC052292
000104*    ADDED GREECE AND CYPRUS.                                   **BC052292
000200******************************************************************
000300 01  WK-LOCAL.
000410     02  LDA-FILLER-1  PIC X(128).                                DN041890
000500     02  LOC-PREV.
000600         05  LOC-DD-P  PIC 99.
000700         05  LOC-MM-P  PIC 99.
000800         05  LOC-YY-P  PIC 99.
000900     02  LOC-CURR.
001000         05  LOC-DD    PIC 99.
001100         05  LOC-MM    PIC 99.
001200         05  LOC-YY    PIC 99.
001210     02  LOC-ECURR REDEFINES LOC-CURR.
001220         05  LOC-ECDTE       PIC 9(6).
001300     02  LOC-CO        PIC X(4).
001410     02  LOC-CONAME    PIC X(47).                                 BC091087
001510     02  LOC-BILLMO               PIC XX.                         BC012687
001515     02  FILLER        PIC XXX.                                   BC091087
001520     02  F                        PIC X.                          BC012687
001600     02  LOC-NEXT      PIC XX.
001700     02  LOC-ERR       PIC X.
001800     02  LOC-ER-PGM    PIC X(8).
002000     02  LOC-DED-EXT   PIC X.                                     DB062088
002100     02  LOC-PROC-SUB  PIC X.                                     DB062088
002200     02  LOC-PREV-SUB-DATE.                                       DB062088
002300         05  LOC-SUB-DD-P        PIC 9(2).                        DB062088
002400         05  LOC-SUB-MM-P        PIC 9(2).                        DB062088
002500         05  LOC-SUB-CCYY-P      PIC 9(4).                        DB062088
002600     02  LOC-CURR-SUB-DATE.                                       DB062088
002700         05  LOC-SUB-DD          PIC 9(2).                        DB062088
002800         05  LOC-SUB-MM          PIC 9(2).                        DB062088
002900         05  LOC-SUB-CCYY        PIC 9(4).                        DB062088
003000     02  LOC-ACCOUNTING-DATE.                                     DB062088
003100         05  LOC-ACCT-MM         PIC 9(2).                        DB062088
003200         05  LOC-ACCT-CCYY       PIC 9(4).                        DB062088
003310     02  LOC-CHOICE              PIC X.                           BB070290
003320     02  FILLER                  PIC X(23).                       BB070290
003400     02  FILLER                  PIC X(41).                       FW072788
003500     02  LOC-INSTALLATION        PIC XX.                          FW072788
003600         88   AUSTRALIA          VALUE "AA".                      FW072788
003700         88   BAHAMAS            VALUE "BA".                      FW072788
003800         88   BANGLADESH         VALUE "BN".                      FW072788
003900         88   DOMINICAN-REPUBLIC VALUE "DR".                      FW072788
004000         88   EL-SALVADOR        VALUE "ES".                      FW072788
004100         88   HONG-KONG          VALUE "HK".                      FW072788
004110         88   HUNGARY            VALUE "HY".                      FW031291
004200         88   IVORY-COAST        VALUE "IC".                      FW072788
004300         88   SPAIN              VALUE "IF".                      FW072788
004400         88   INDONESIA          VALUE "IN".                      FW072788
004500         88   JORDAN             VALUE "JO".                      FW072788
004601         88   KENYA              VALUE "KY".                      BC100389
004700         88   KOREA              VALUE "KO".                      FW072788
004800         88   NIGERIA            VALUE "NG".                      FW072788
004900         88   NICARAQUA          VALUE "NI".                      FW072788
005000         88   NEW-ZEALAND        VALUE "NZ".                      FW072788
005100         88   SHARJAH            VALUE "OM".                      FW072788
005200         88   PANAMA             VALUE "PA".                      FW072788
005300         88   PORTUGAL           VALUE "PO".                      FW072788
005400         88   PUERTO-RICO        VALUE "PR".                      FW072788
005500         88   SURINAME           VALUE "SU".                      FW072788
005600         88   WILMINGTON         VALUE "WL".                      FW072788
005601         88   TRINIDAD           VALUE "TD".                      BC100389
005602         88   JAMAICA            VALUE "JM".                      BC100389
005603         88   TAIWAN             VALUE "TW".                      FW031291
005603         88   TURKEY             VALUE "TK".                      FW031291
005604         88   LEBANON-OFFICE     VALUE "LB".                      BC081491
005605         88  GREECE              VALUE "GR".                      BC052292
005606         88  CYPRUS              VALUE "CY".                      BC052292
005700                                                                  FW072788
005800     02  FILLER                  PIC XX.                          FW092488
005900     02  LOC-PRG-NXT             PIC XX.                          FW092488
006000     02  LOC-KEY-NXT.                                             FW092488
006100         05  LOC-CO-NXT          PIC X(4).                        FW092688
006200         05  LOC-POL-NXT         PIC X(10).                       FW092688
006300         05  LOC-RID-NXT         PIC X(2).                        FW092688
006310     02  LOC-USER                PIC X(08).                       DB102588
006600     02  LOC-SE-DEPT             PIC XXX.                         FW121688
006700     02  LOC-SE-LEVEL            PIC 99.                          FW121688
006900     02  LOC-CURR-YEAR           PIC 9(4).                        FW121289
007100     02  CS-PROGRAM-IND          PIC X.                           BC111792
007200     02  CX-PROGRAM-IND          PIC X.                           BC111792
007200     02  LOC-PLAN                PIC X(10).                       BC111792
007200     02  LOC-PLAN-HI             PIC X(05).                       BC111792
007000     02  FILLER                  PIC X(159).                      BC111792
007000     02  FILLER                  PIC X(387).                      VU990414
007000     02  LOC-APW-DD              PIC 99.                          VU990414
007000     02  LOC-APW-MM              PIC 99.                          VU990414
007000     02  LOC-APW-YR              PIC 9(4).                        VU990414
007000     02  LOC-APW                 PIC X.                           VU990414
           02  EXTRACT-FLAG            PIC X.                           VU990414
           02  EXTRACT-DATE            PIC X(8).                        VU990414
           02  SMALL-CYCLE             PIC X(1).
           02  AUTO-DAYS               PIC X(1).



