# oracle_pdb_ass_II_29571_Larissa

# Oracle Pluggable Database Assignment II

*Student:* Keza INGABIRE Larissa 

*Student ID:* 29571

## Overview
This assignment demonstrates practical understanding of:
 Oracle Multitenant Architecture
 Creation and deletion of PDBs
 User management inside PDB
 Oracle Enterprise Manager usage
 
## Oracle Environment

Oracle Database 21c Express Edition

SQL Plus

Oracle Enterprise Manager Database Express

  
## Task 1: Create Permanent PDB
*PDB Name:* la_pdb_29571
*Username:* larissa_plsqlauca_29571

### Process:
1. Connected to CDB as SYSDBA
2. Created PDB with specified naming convention
3. Created admin user inside PDB
4. Opened PDB and verified status

### Screenshots:
 Connected to CDB as SYSDBA
 ![pluggable](https://github.com/user-attachments/assets/1d0e8ee5-7540-43c9-8025-39db55d806fb)


 Created PDB with specified naming convention
![SHOW](https://github.com/user-attachments/assets/01d488bf-0439-4b4e-85c8-5fc0940932be)


Created admin user inside PDB
![user](https://github.com/user-attachments/assets/a983707f-7998-4712-9ec7-285b888d66c8)



## Task 2: Create and Delete Temporary PDB
*Temporary PDB Name:* ca_to_delete_pdb_29860

### Process:
1. Created temporary PDB
2. Verified existence
3. Closed PDB
4. Dropped PDB including datafiles
5. Confirmed successful deletion
   

### Screenshots:

Created temporary PDB
![temporary](https://github.com/user-attachments/assets/42970c5a-6e96-4523-bd4b-3880ffff57ee)

PDB deletion Commands and results 
![drop](https://github.com/user-attachments/assets/936c8558-735c-4aa7-9983-608047f52b01)

## Task 3: Oracle SQL Developer
Configured Oracle SQL Developer to connect to both the Container Database (CDB) and the created Pluggable Database (PDB).

### Configuration:
- *CDB Connection:* Successfully established
- *PDB Connection:* Connected as [YourFirstName]plsqlauca[StudentID]
- *PDB Status:* READ WRITE mode confirmed

### Verification Queries:
1. Listed all PDBs in the container
2. Verified user account in the PDB
3. Confirmed connection context

### Screenshots:
![SCR 1](https://github.com/user-attachments/assets/2a4c6009-7f53-4ad2-a4d8-05398bf4ab64)

![SCR 2](https://github.com/user-attachments/assets/89bb74c4-680e-4e3d-97a0-44af1c3cbce7)

## Challenges Encountered
OEM not available on Oracle 23ai Free,	Used Oracle SQL Developer 24.3.1 as dashboard alternative

## Integrity Statement
I certify that this work is my own and was completed in accordance with academic integrity policies. All screenshots are authentic and represent work performed by me.



*Repository Link:* https://github.com/Kezalarissa/-oracle_pdb_ass_II_29571_Larissa/edit/main/README.md
