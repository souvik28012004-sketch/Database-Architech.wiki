TERMINAL2:
[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 0
drwxrwxr-x. 2 oracle oinstall 6 Nov 13 03:19 expdp_bkp
[oracle@localhost u02]$ su
Password: 
[root@localhost u02]# mkdir -p /u02/expdp
[root@localhost u02]# chown -R oracle:oinstall /u02
[root@localhost u02]# chmod -R 775 /u02
[root@localhost u02]# su oracle
[oracle@localhost u02]$ cd /u02/expdp
[oracle@localhost expdp]$ pwd
/u02/expdp
[oracle@localhost expdp]$

TERMINAL1:
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Nov 13 03:48:54 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1375731600 bytes
Fixed Size		    8896400 bytes
Variable Size		  922746880 bytes
Database Buffers	  436207616 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> craete directory sujit as '/u02/expdp';
SP2-0734: unknown command beginning "craete dir..." - rest of line ignored.
SQL> create directory sujit as '/u02/expdp';

Directory created.

SQL> grant read,write directory sujit to system;
grant read,write directory sujit to system
           *
ERROR at line 1:
ORA-00990: missing or invalid privilege


SQL> grant read,write on directory sujit to system;

Grant succeeded.

SQL> !expdp system/oracle directory=sujit dumpfile=scott.dmp logfile=scott.log schemas=scott

Export: Release 19.0.0.0.0 - Production on Fri Nov 13 04:05:01 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_SCHEMA_01":  system/******** directory=sujit dumpfile=scott.dmp logfile=scott.log schemas=scott 
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_SCHEMA_01 is:
  /u02/expdp/scott.dmp
Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed at Fri Nov 13 04:05:45 2026 elapsed 0 00:00:43


SQL> !expdp system/oracle directory=sujit dumpfile=tbs_users_prod.dmp logfile=tbs_users_prod.log tablespaces=users

Export: Release 19.0.0.0.0 - Production on Fri Nov 13 04:07:31 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_TABLESPACE_01":  system/******** directory=sujit dumpfile=tbs_users_prod.dmp logfile=tbs_users_prod.log tablespaces=users 
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "SHA_ADMIN"."EMP"                           5.968 KB       3 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_TABLESPACE_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_TABLESPACE_01 is:
  /u02/expdp/tbs_users_prod.dmp
Job "SYSTEM"."SYS_EXPORT_TABLESPACE_01" successfully completed at Fri Nov 13 04:07:44 2026 elapsed 0 00:00:11


SQL> !expdp system/oracle directory=sujit dumpfile=tab_emp_scott.dmp logfile=tab_emp_scott.log tables=scott.emp

Export: Release 19.0.0.0.0 - Production on Fri Nov 13 04:14:40 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_TABLE_01":  system/******** directory=sujit dumpfile=tab_emp_scott.dmp logfile=tab_emp_scott.log tables=scott.emp 
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
Master table "SYSTEM"."SYS_EXPORT_TABLE_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_TABLE_01 is:
  /u02/expdp/tab_emp_scott.dmp
Job "SYSTEM"."SYS_EXPORT_TABLE_01" successfully completed at Fri Nov 13 04:14:52 2026 elapsed 0 00:00:11


SQL> 
