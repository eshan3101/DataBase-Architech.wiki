1:Login as Oracle User
    a)Check environment variables.

<img width="413" height="64" alt="image" src="https://github.com/user-attachments/assets/247478ec-21ac-4cc1-9698-1369c85ce363" />

    b)If SID is not set:

<img width="440" height="128" alt="image" src="https://github.com/user-attachments/assets/b3824277-9b9f-44ed-9d86-8c9d6c13cb74" />

2: Create Required Directories and checking it
<img width="610" height="163" alt="image" src="https://github.com/user-attachments/assets/454f41e1-c35b-4593-8325-142bc50aad04" />

3:Create Password File
   a)Create Password File
<img width="1011" height="430" alt="image" src="https://github.com/user-attachments/assets/e1d1e37b-5a9e-4440-9e04-8c02f4ebf885" />

4:Verify the Password File
   > ls -l $ORACLE_HOME/dbs/orapwPROD
<img width="936" height="63" alt="image" src="https://github.com/user-attachments/assets/38d079b1-5a24-48dc-bf54-9475bc62260f" />

5: Check the SID
    > echo $ORACLE_SID
<img width="437" height="77" alt="image" src="https://github.com/user-attachments/assets/9245cd16-4ff3-4334-8961-03dcf53bffff" />

6: Create the Required Directories
   > mkdir -p /u01/app/oracle/oradata/PROD
   > mkdir -p /u01/app/oracle/admin/PROD/adump
   > mkdir -p /u01/app/oracle/admin/PROD/pfile
   > mkdir -p /u01/app/oracle/fast_recovery_area
<img width="729" height="153" alt="image" src="https://github.com/user-attachments/assets/58817d9a-9a1d-48b4-b287-16ca0d8b1cc7" />

7: Create the PFILE
   a) Open the file: vi $ORACLE_HOME/dbs/initPROD.ora
   b) Press i to enter insert mode
   c) db_name='PROD'
      memory_target=600M
      processes=300
      audit_file_dest='/u01/app/oracle/admin/PROD/adump'
      db_block_size=8192
      compatible='19.0.0'
      control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/oradata/PROD/control02.ctl'
      undo_management=AUTO
      undo_tablespace='UNDOTBS1'
      db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
      db_recovery_file_dest_size=2G
      diagnostic_dest='/u01/app/oracle'
   d)Press Esc
   e)Type- :wq and enter

8: Verify the PFILE
<img width="971" height="263" alt="image" src="https://github.com/user-attachments/assets/8e6cc403-a55c-4cbd-8479-5cb93a35b769" />

9:Login to SQL*Plus
<img width="632" height="184" alt="image" src="https://github.com/user-attachments/assets/341eb130-2629-4184-9111-6bbcce548f3f" />

10: Start the Instance in NOMOUNT
<img width="615" height="180" alt="image" src="https://github.com/user-attachments/assets/e97843fa-2a99-41dd-ac6a-fc3ce1d01948" />

11: Create the Database
<img width="1380" height="679" alt="image" src="https://github.com/user-attachments/assets/1abf7e87-e75f-4d9a-ac23-f1dc66b2b158" />

12:Create the SPFILE
<img width="608" height="123" alt="image" src="https://github.com/user-attachments/assets/dc9cb1ff-153d-40d9-b873-f9c5f3a1bb1c" />

13:Verify the SPFILE
<img width="807" height="177" alt="image" src="https://github.com/user-attachments/assets/ed304cd5-c328-4d26-8d62-bc9229cb2ec9" />




