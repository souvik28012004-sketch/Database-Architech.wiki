[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u23/app/oracle

[oracle@localhost ~]$ sqlplus sys/oracle as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Jan 20 18:40:34 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.select

Total System Global Area 1191181696 bytes
Fixed Size		    8895872 bytes
Variable Size		  754974720 bytes
Database Buffers	  419430400 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------
/u23/app/oracle/oradata/PROD/control01.ctl
/u23/app/oracle/fast_recovery_area/PROD/control02.ctl

SQL> shu immediate;
Database closed.
Database dismounted.    
ORACLE instance shut down.
SQL> !   
[oracle@localhost PROD]$ su root   
Password:

[root@localhost PROD]# mkdir -p /u24   

[oracle@localhost ~]$ cd /u23/app/oracle/oradata/PROD   
[oracle@localhost PROD]$ ll
total 2508752
-rw-r-----. 1 oracle oinstall  10600448 Jan 20 18:43 control01.ctl
-rw-r-----. 1 oracle oinstall  52436992 Jan 20 18:43 dhiraj01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Jan 20 18:43 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Jan 20 18:40 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Jan 20 18:40 redo03.log
-rw-r-----. 1 oracle oinstall 576724992 Jan 20 18:43 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 933240832 Jan 20 18:43 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Jan 20 11:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Jan 20 18:43 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Jan 20 18:43 users01.dbf

[oracle@localhost PROD]$ cp control01.ctl /u24/control03.ctl   

[root@localhost PROD]# chown -R oracle:oinstall /u24    
[root@localhost PROD]# chmod -R 775 /u24                 (
[root@localhost PROD]# cd /u24
[root@localhost u24]# ll
total 10352
-rw-r-----. 1 oracle oinstall 10600448 Jan 20 18:44 control03.ctl

[root@localhost u24]# sqlplus sys/oracle as sysdba   (os thke sql jawa hcche)

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Jan 20 18:50:32 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount 
ORACLE instance started.

Total System Global Area 1191181696 bytes
Fixed Size		    8895872 bytes
Variable Size		  754974720 bytes
Database Buffers	  419430400 bytes
Redo Buffers		    7880704 bytes

SQL> alter system set control_files='/u23/app/oracle/oradata/PROD/control01.ctl',
  2  '/u23/app/oracle/fast_recovery_area/PROD/control02.ctl',
  3  '/u24/control03.ctl'
  4  scope= spfile;                 

System altered.

SQL> shu immediate;
ORA-01507: database not mounted


ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1191181696 bytes
Fixed Size		    8895872 bytes
Variable Size		  754974720 bytes
Database Buffers	  419430400 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------
/u23/app/oracle/oradata/PROD/control01.ctl
/u23/app/oracle/fast_recovery_area/PROD/control02.ctl
/u24/control03.ctl



SQL> alter system set control_files='/u23/app/oracle/oradata/PROD/control01.ctl',
  2  '/u23/app/oracle/fast_recovery_area/PROD/control02.ctl'
  4  scope= spfile;                (drop kra hcche controlfile)

System altered.

SQL> shu immediate;
ORA-01507: database not mounted


ORACLE instance shut down.

SQL> startup
ORACLE instance started.

Total System Global Area 1191181696 bytes
Fixed Size		    8895872 bytes
Variable Size		  754974720 bytes
Database Buffers	  419430400 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> select name from v$controlfile;
alter
NAME
-------start-------------------------------------------------------------------------
/u23/app/oracle/oradata/PROD/control01.ctl
/u23/app/oracle/fast_recovery_area/PROD/control02.ctl