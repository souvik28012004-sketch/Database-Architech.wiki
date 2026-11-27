[oracle@localhost ~]$ cat /etc/oratab (er dara ki ki database ache sta dekha hoy)_
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Nov 7 04:35:03 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1375731600 bytes
Fixed Size		    8896400 bytes
Variable Size		  889192448 bytes
Database Buffers	  469762048 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> select name from v$controlfile;  (controlfile er location dekha hoy)

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/control01.ctl
/u01/app/oracle/fast_recovery_area/PROD/control02.ctl

SQL> select file_name from dba_data_files;  (ki ki datafile ache seta dekha hoy)
startuo
FILE_NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup nomount;
ORACLE instance started.

Total System Global Area 1375731600 bytes
Fixed Size		    8896400 bytes
Variable Size		  889192448 bytes
Database Buffers	  469762048 bytes
Redo Buffers		    7880704 bytes
SQL> select name from v$controlfile;

no rows selected   (cause nomount mode controlfile read kra jay na)

SQL> select file_name from dba_data_files;
select file_name from dba_data_files
                      *
ERROR at line 1:   (cause nomount mode datafile read kra jay na)
ORA-01219: database or pluggable database not open: queries allowed on fixed
tables or views only



SQL> show parameter control_files   (controlfile er location dekha hoy)

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl
SQL> alter database mount;   (mount mode change kora hcche)

Database altered.

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/control01.ctl
/u01/app/oracle/fast_recovery_area/PROD/control02.ctl

SQL> select file_name from dba_data_files;
select file_name from dba_data_files
                      *
ERROR at line 1:
ORA-01219: database or pluggable database not open: queries allowed on fixed
tables or views only


SQL> 
SQL> alter database open;

Database altered.

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/control01.ctl
/u01/app/oracle/fast_recovery_area/PROD/control02.ctl

SQL> select file_name from dba_data_files;

FILE_NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf

SQL> select file_name from dba_temp_files;   (temp file ki ki information ache sta dkhr jnno)

FILE_NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/temp01.dbf

SQL> create tablespace sha datafile'/u01/app/oracle/oradata/PROD/sha01.dbf' size 200M;  (sha name small tablespace creat kora hcche)       


Tablespace created.

SQL> SQL> 
SQL> select tablespace_name,file_name from dba_data_files;

TABLESPACE_NAME
------------------------------
FILE_NAME
--------------------------------------------------------------------------------
SYSTEM
/u01/app/oracle/oradata/PROD/system01.dbf

SYSAUX
/u01/app/oracle/oradata/PROD/sysaux01.dbf

UNDOTBS1
/u01/app/oracle/oradata/PROD/undotbs01.dbf


TABLESPACE_NAME
------------------------------
FILE_NAME
--------------------------------------------------------------------------------
USERS
/u01/app/oracle/oradata/PROD/users01.dbf

SHA
/u01/app/oracle/oradata/PROD/sha01.dbf


SQL> set line 200 pages 200
SQL> /

TABLESPACE_NAME
------------------------------
FILE_NAME
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
SYSTEM
/u01/app/oracle/oradata/PROD/system01.dbf

SYSAUX
/u01/app/oracle/oradata/PROD/sysaux01.dbf

UNDOTBS1
/u01/app/oracle/oradata/PROD/undotbs01.dbf

USERS
/u01/app/oracle/oradata/PROD/users01.dbf

SHA
/u01/app/oracle/oradata/PROD/sha01.dbf


SQL> col FILE_NAME for a70
SQL> /

TABLESPACE_NAME 	       FILE_NAME
------------------------------ ----------------------------------------------------------------------
SYSTEM			       /u01/app/oracle/oradata/PROD/system01.dbf
SYSAUX			       /u01/app/oracle/oradata/PROD/sysaux01.dbf
UNDOTBS1		       /u01/app/oracle/oradata/PROD/undotbs01.dbf
USERS			       /u01/app/oracle/oradata/PROD/users01.dbf
SHA			       /u01/app/oracle/oradata/PROD/sha01.dbf

SQL> alter tablespace sha add datafile '/u01/app/oracle/oradata/PROD/sha02.dbf' size 100M;   (sha2 name r ekta tablespace add kra hcche)

Tablespace altered.

SQL> select tablespace_name,file_name from dba_data_files;

TABLESPACE_NAME 	       FILE_NAME
------------------------------ ----------------------------------------------------------------------
SYSTEM			       /u01/app/oracle/oradata/PROD/system01.dbf
SYSAUX			       /u01/app/oracle/oradata/PROD/sysaux01.dbf
UNDOTBS1		       /u01/app/oracle/oradata/PROD/undotbs01.dbf
USERS			       /u01/app/oracle/oradata/PROD/users01.dbf
SHA			       /u01/app/oracle/oradata/PROD/sha01.dbf
SHA			       /u01/app/oracle/oradata/PROD/sha02.dbf

6 rows selected.




SQL> select tablespace_name,file_name,round(bytes /1024/1024 ) as size_mb from dba_data_files;   (size check kra hcche)

TABLESPACE_NAME 	       FILE_NAME								 SIZE_MB
------------------------------ ---------------------------------------------------------------------- ----------
SYSTEM			       /u01/app/oracle/oradata/PROD/system01.dbf				     910
SYSAUX			       /u01/app/oracle/oradata/PROD/sysaux01.dbf				     600
UNDOTBS1		       /u01/app/oracle/oradata/PROD/undotbs01.dbf				     340
USERS			       /u01/app/oracle/oradata/PROD/users01.dbf 				       5
SHA			       /u01/app/oracle/oradata/PROD/sha01.dbf					     200
SHA			       /u01/app/oracle/oradata/PROD/sha02.dbf					     100

6 rows selected.

SQL> alter database datafile '/u01/app/oracle/oradata/PROD/sha02.dbf' resize 200M;   (size change kra hcche)

Database altered.

SQL> select tablespace_name,file_name,round(bytes /1024/1024 ) as size_mb from dba_data_files;    ((size check kra hcche)

TABLESPACE_NAME 	       FILE_NAME								 SIZE_MB
------------------------------ ---------------------------------------------------------------------- ----------
SYSTEM			       /u01/app/oracle/oradata/PROD/system01.dbf				     910
SYSAUX			       /u01/app/oracle/oradata/PROD/sysaux01.dbf				     600
UNDOTBS1		       /u01/app/oracle/oradata/PROD/undotbs01.dbf				     340
USERS			       /u01/app/oracle/oradata/PROD/users01.dbf 				       5
SHA			       /u01/app/oracle/oradata/PROD/sha01.dbf					     200
SHA			       /u01/app/oracle/oradata/PROD/sha02.dbf					     200

6 rows selected.



SQL> create bigfile tablespace kol datafile'/u01/app/oracle/oradata/PROD/kol01' size 200M;    (bigfile creat kra hcche)

Tablespace created.

SQL> select tablespace_name,file_name,round(bytes /1024/1024 ) as size_mb from dba_data_files;

TABLESPACE_NAME 	       FILE_NAME								 SIZE_MB
------------------------------ ---------------------------------------------------------------------- ----------
SYSTEM			       /u01/app/oracle/oradata/PROD/system01.dbf				     910
SYSAUX			       /u01/app/oracle/oradata/PROD/sysaux01.dbf				     600
UNDOTBS1		       /u01/app/oracle/oradata/PROD/undotbs01.dbf				     340
USERS			       /u01/app/oracle/oradata/PROD/users01.dbf 				       5
SHA			       /u01/app/oracle/oradata/PROD/sha01.dbf					     200
SHA			       /u01/app/oracle/oradata/PROD/sha02.dbf					     200
KOL			       /u01/app/oracle/oradata/PROD/kol01					     200

7 rows selected.



SQL> DESC DBA_TABLESPACES;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 TABLESPACE_NAME												   NOT NULL VARCHAR2(30)
 BLOCK_SIZE													   NOT NULL NUMBER
 INITIAL_EXTENT 													    NUMBER
 NEXT_EXTENT														    NUMBER
 MIN_EXTENTS													   NOT NULL NUMBER
 MAX_EXTENTS														    NUMBER
 MAX_SIZE														    NUMBER
 PCT_INCREASE														    NUMBER
 MIN_EXTLEN														    NUMBER
 STATUS 														    VARCHAR2(9)
 CONTENTS														    VARCHAR2(21)
 LOGGING														    VARCHAR2(9)
 FORCE_LOGGING														    VARCHAR2(3)
 EXTENT_MANAGEMENT													    VARCHAR2(10)
 ALLOCATION_TYPE													    VARCHAR2(9)
 PLUGGED_IN														    VARCHAR2(3)
 SEGMENT_SPACE_MANAGEMENT												    VARCHAR2(6)
 DEF_TAB_COMPRESSION													    VARCHAR2(8)
 RETENTION														    VARCHAR2(11)
 BIGFILE														    VARCHAR2(3)
 PREDICATE_EVALUATION													    VARCHAR2(7)
 ENCRYPTED														    VARCHAR2(3)
 COMPRESS_FOR														    VARCHAR2(30)
 DEF_INMEMORY														    VARCHAR2(8)
 DEF_INMEMORY_PRIORITY													    VARCHAR2(8)
 DEF_INMEMORY_DISTRIBUTE												    VARCHAR2(15)
 DEF_INMEMORY_COMPRESSION												    VARCHAR2(17)
 DEF_INMEMORY_DUPLICATE 												    VARCHAR2(13)
 SHARED 														    VARCHAR2(13)
 DEF_INDEX_COMPRESSION													    VARCHAR2(8)
 INDEX_COMPRESS_FOR													    VARCHAR2(13)
 DEF_CELLMEMORY 													    VARCHAR2(14)
 DEF_INMEMORY_SERVICE													    VARCHAR2(12)
 DEF_INMEMORY_SERVICE_NAME												    VARCHAR2(1000)
 LOST_WRITE_PROTECT													    VARCHAR2(7)
 CHUNK_TABLESPACE													    VARCHAR2(1)

SQL> select TABLESPACE_NAME,STATUS,BIGFILE from dba_tablespaces;

TABLESPACE_NAME 	       STATUS	 BIG
------------------------------ --------- ---
SYSTEM			       ONLINE	 NO
SYSAUX			       ONLINE	 NO
UNDOTBS1		       ONLINE	 NO
TEMP			       ONLINE	 NO
USERS			       ONLINE	 NO
SHA			       ONLINE	 NO
KOL			       ONLINE	 YES

7 rows selected.

SQL> 
