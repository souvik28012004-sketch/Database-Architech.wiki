[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod                    
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Nov 25 05:27:52 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

staConnected to an idle instance.

SQL> startup
SP2-0042: unknown command "stastartup" - rest of line ignored.
SQL> startup
ORACLE instance started.

Total System Global Area 1375731600 bytes
Fixed Size		    8896400 bytes
Variable Size		  956301312 bytes
Database Buffers	  402653184 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> select * from v$logfile;


    GROUP# STATUS  TYPE    MEMBER								  IS_	  CON_ID
---------- ------- ------- ---------------------------------------------------------------------- --- ----------
	 3	   ONLINE  /u01/app/oracle/oradata/PROD/redo03.log				  NO	       0
	 2	   ONLINE  /u01/app/oracle/oradata/PROD/redo02.log				  NO	       0
	 1	   ONLINE  /u01/app/oracle/oradata/PROD/redo01.log				  NO	       0


SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      13  209715200	   512		1 YES INACTIVE		     3994299 24-NOV-26	    4115495 25-NOV-26	       0
	 2	    1	      14  209715200	   512		1 NO  CURRENT		     4115495 25-NOV-26	 1.8447E+19		       0
	 3	    1	      12  209715200	   512		1 YES INACTIVE		     3874608 17-NOV-26	    3994299 24-NOV-26	       0



SQL> alter system switch logfile;

System altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      13  209715200	   512		1 YES INACTIVE		     3994299 24-NOV-26	    4115495 25-NOV-26	       0
	 2	    1	      14  209715200	   512		1 YES ACTIVE		     4115495 25-NOV-26	    4116698 25-NOV-26	       0
	 3	    1	      15  209715200	   512		1 NO  CURRENT		     4116698 25-NOV-26	 1.8447E+19		       0

SQL> alter database add logfile group 4 ('/u01/app/oracle/oradata/PROD/redo04.log') size 200M;

Database altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      13  209715200	   512		1 YES INACTIVE		     3994299 24-NOV-26	    4115495 25-NOV-26	       0
	 2	    1	      14  209715200	   512		1 YES INACTIVE		     4115495 25-NOV-26	    4116698 25-NOV-26	       0
	 3	    1	      15  209715200	   512		1 NO  CURRENT		     4116698 25-NOV-26	 1.8447E+19		       0
	 4	    1	       0  209715200	   512		1 YES UNUSED			   0			  0		       0

SQL> select * from v$logfile;

    GROUP# STATUS  TYPE    MEMBER								  IS_	  CON_ID
---------- ------- ------- ---------------------------------------------------------------------- --- ----------
	 3	   ONLINE  /u01/app/oracle/oradata/PROD/redo03.log				  NO	       0
	 2	   ONLINE  /u01/app/oracle/oradata/PROD/redo02.log				  NO	       0
	 1	   ONLINE  /u01/app/oracle/oradata/PROD/redo01.log				  NO	       0
	 4	   ONLINE  /u01/app/oracle/oradata/PROD/redo04.log				  NO	       0

SQL> alter system switch logfile;

System altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      13  209715200	   512		1 YES INACTIVE		     3994299 24-NOV-26	    4115495 25-NOV-26	       0
	 2	    1	      14  209715200	   512		1 YES INACTIVE		     4115495 25-NOV-26	    4116698 25-NOV-26	       0
	 3	    1	      15  209715200	   512		1 YES ACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0
	 4	    1	      16  209715200	   512		1 NO  CURRENT		     4116799 25-NOV-26	 1.8447E+19		       0

SQL> alter system switch logfile;

System altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      17  209715200	   512		1 NO  CURRENT		     4116838 25-NOV-26	 1.8447E+19		       0
	 2	    1	      14  209715200	   512		1 YES INACTIVE		     4115495 25-NOV-26	    4116698 25-NOV-26	       0
	 3	    1	      15  209715200	   512		1 YES ACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0
	 4	    1	      16  209715200	   512		1 YES ACTIVE		     4116799 25-NOV-26	    4116838 25-NOV-26	       0


SQL> alter system switch logfile;

System altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      17  209715200	   512		1 YES ACTIVE		     4116838 25-NOV-26	    4116856 25-NOV-26	       0
	 2	    1	      18  209715200	   512		1 NO  CURRENT		     4116856 25-NOV-26	 1.8447E+19		       0
	 3	    1	      15  209715200	   512		1 YES ACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0
	 4	    1	      16  209715200	   512		1 YES ACTIVE		     4116799 25-NOV-26	    4116838 25-NOV-26	       0

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      17  209715200	   512		1 YES ACTIVE		     4116838 25-NOV-26	    4116856 25-NOV-26	       0
	 2	    1	      18  209715200	   512		1 NO  CURRENT		     4116856 25-NOV-26	 1.8447E+19		       0
	 3	    1	      15  209715200	   512		1 YES ACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0
	 4	    1	      16  209715200	   512		1 YES ACTIVE		     4116799 25-NOV-26	    4116838 25-NOV-26	       0


SQL> alter database add logfile group 5 ('/u01/app/oracle/oradata/PROD/redo05.log') size 200M;

Database altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      17  209715200	   512		1 YES INACTIVE		     4116838 25-NOV-26	    4116856 25-NOV-26	       0
	 2	    1	      18  209715200	   512		1 NO  CURRENT		     4116856 25-NOV-26	 1.8447E+19		       0
	 3	    1	      15  209715200	   512		1 YES INACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0
	 4	    1	      16  209715200	   512		1 YES INACTIVE		     4116799 25-NOV-26	    4116838 25-NOV-26	       0
	 5	    1	       0  209715200	   512		1 YES UNUSED			   0			  0		       0
	 
5 rows selected.

SQL> select * from v$logfile;

    GROUP# STATUS  TYPE    MEMBER								  IS_	  CON_ID
---------- ------- ------- ---------------------------------------------------------------------- --- ----------
	 3	   ONLINE  /u01/app/oracle/oradata/PROD/redo03.log				  NO	       0
	 2	   ONLINE  /u01/app/oracle/oradata/PROD/redo02.log				  NO	       0
	 1	   ONLINE  /u01/app/oracle/oradata/PROD/redo01.log				  NO	       0
	 4	   ONLINE  /u01/app/oracle/oradata/PROD/redo04.log				  NO	       0
	 5	   ONLINE  /u01/app/oracle/oradata/PROD/redo05.log				  NO	       0

6 rows selected.

SQL> alter database drop logfile group 5;

Database altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      17  209715200	   512		1 YES INACTIVE		     4116838 25-NOV-26	    4116856 25-NOV-26	       0
	 2	    1	      18  209715200	   512		1 NO  CURRENT		     4116856 25-NOV-26	 1.8447E+19		       0
	 3	    1	      15  209715200	   512		1 YES INACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0
	 4	    1	      16  209715200	   512		1 YES INACTIVE		     4116799 25-NOV-26	    4116838 25-NOV-26	       0

SQL> alter database drop logfile group 4;

Database altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 1	    1	      17  209715200	   512		1 YES INACTIVE		     4116838 25-NOV-26	    4116856 25-NOV-26	       0
	 2	    1	      18  209715200	   512		1 NO  CURRENT		     4116856 25-NOV-26	 1.8447E+19		       0
	 3	    1	      15  209715200	   512		1 YES INACTIVE		     4116698 25-NOV-26	    4116799 25-NOV-26	       0

SQL> 


