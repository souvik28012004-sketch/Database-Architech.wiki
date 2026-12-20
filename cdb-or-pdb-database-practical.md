<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_42_05" src="https://github.com/user-attachments/assets/db60288e-f6c9-41d3-8349-9cf935612d59" />
<img width="1920" height="991" alt="Screenshot 16-12-2026 15_43_11" src="https://github.com/user-attachments/assets/4b40f20a-e286-44db-92e2-2b409c8a5382" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_43_30" src="https://github.com/user-attachments/assets/f190b260-17d3-4410-be85-de7a76626ef2" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_44_04" src="https://github.com/user-attachments/assets/38e3282b-e104-42a2-a983-3eebd5e2ad2f" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_44_14" src="https://github.com/user-attachments/assets/52791b8a-7843-4285-9c20-f953f5cb6a49" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_44_31" src="https://github.com/user-attachments/assets/ff60ffff-9ba0-457a-9422-f4fee94d9f9a" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_44_41" src="https://github.com/user-attachments/assets/35d5c45b-fa0b-4574-8d83-932051e18703" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_44_49" src="https://github.com/user-attachments/assets/b20efba5-80e9-4509-a79a-219eeca44a7c" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_44_59" src="https://github.com/user-attachments/assets/5710dd8f-4b15-4bcf-95d1-2d3f2be391f2" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_45_19" src="https://github.com/user-attachments/assets/63334f98-f26b-4020-80d3-60fb40508088" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_45_36" src="https://github.com/user-attachments/assets/969565c1-ee25-41c9-bff2-da96ef0f7e57" />
<img width="1920" height="991" alt="dhiraj Clone  Running  - Oracle VirtualBox 16-12-2026 15_45_47" src="https://github.com/user-attachments/assets/185287e4-90bc-40ec-9048-d5c98b97d025" />
  

SQL> startup
ORACLE instance started.

Total System Global Area 1795159792 bytes
Fixed Size		    9135856 bytes
Variable Size		 1157627904 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7639040 bytes
Database mounted.
Database opened.
SQL> clear screen

SQL> ! netmgr

SQL> !
[oracle@localhost ~]$ lsnrctl start listner

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 16-DEC-2026 05:44:43

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listner/alert/log.xml
TNS-01151: Missing listener name, listner, in LISTENER.ORA

Listener failed to start. See the error message(s) above...

[oracle@localhost ~]$ lsnrctl start listner 

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 16-DEC-2026 05:46:16

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

^Z
[1]+  Stopped                 lsnrctl start listner
[oracle@localhost ~]$ lsnrctl start 

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 16-DEC-2026 05:46:35

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.56.11)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.56.11)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                16-DEC-2026 05:46:35
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.56.11)(PORT=1521)))
Services Summary...
Service "cdb" has 1 instance(s).
  Instance "cdb", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully
[oracle@localhost ~]$ tnsping cdb

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 16-DEC-2026 05:47:16

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.11)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = cdb)))
OK (0 msec)
[oracle@localhost ~]$ netmgr
[oracle@localhost ~]$ tnsping pdb

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 16-DEC-2026 05:52:07

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.11)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = pdb)))
OK (10 msec)
[oracle@localhost ~]$ 
