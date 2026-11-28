

//NEWNEWNEW

STRTCPSVR *SSHD
ENDTCPSVR *SSHD

DSPPGMREF PGM(MYLIB/*ALL)        
          OUTPUT(*OUTFILE)       
          OBJTYPE(*ALL)          
          OUTFILE(MYLIB/MYLIBREF)

          OUTMBR(*FIRST *ADD)     

SELECT * FROM KALLIAS.PGMREF
WHERE WHFNAM = 'LLDCA'
  AND WHFUSG <> 1
ORDER BY WHLIB, WHPNAM;


//



snd-msg *info 'Hello world again';
snd-msg *DIAG 'My diagnostic message' %TARGET(*EXT) ;
snd-msg *STATUS 'My status message' %TARGET(*EXT) ;
snd-msg *NOTIFY 'My notification message' %TARGET(*EXT) ;
snd-msg *COMP 'Program has completed' %TARGET(*PGMBDY:1) ;

snd-msg 'Customer: ' + customerName;
snd-msg 'Price: ' + %char(price);
snd-msg 'Total with TAX: ' + %char(totalPrice);


//


