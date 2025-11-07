# Listener and TNSnames:

## 1. Create listener with port 1721 via netmgr?
### Ans : Open netmgr tool:
 
<img width="778" height="140" alt="image" src="https://github.com/user-attachments/assets/e8e5a9ce-30ee-4841-adcb-fa6275126e38" />

### Note: Environment must be set before opening ‘netmgr’


### Steps inside netmgr:
###   - Navigate to Listeners → Add → Name: LISTENER
###   - Protocol: TCP/IP
###   - Host: 10.0.2.15
###   - Port: 1721
 
<img width="940" height="790" alt="image" src="https://github.com/user-attachments/assets/5afe53cd-86b1-4731-9b63-98f46a8a4817" />


### After this, we need to select- Database Services
### To set, 
### Global Database Name: prod
### SID: prod
 
<img width="940" height="788" alt="image" src="https://github.com/user-attachments/assets/397dfab2-e424-4d10-b6dc-9688d93b7d6d" />



### Note: Hostname/IP can be found from 
### $ifconfig
 
<img width="940" height="225" alt="image" src="https://github.com/user-attachments/assets/7f2fc793-1a6c-4705-ab59-50e9273e70e0" />

### Save and exit. 
### This updates listener.ora under $ORACLE_HOME/network/admin.

## 2. Create TNSnames file with manual method?
### Ans : First need to go to path $ORACLE_HOME/network/admin/
### And then we need to open or create tnsnames.ora.

### Previously we had,
 
<img width="940" height="247" alt="image" src="https://github.com/user-attachments/assets/eaf59161-ab7c-45c3-93e7-9362b1d57339" />


### After creating and editing, file tnsnames.ora is created.
 
<img width="940" height="239" alt="image" src="https://github.com/user-attachments/assets/5dbe3d15-e9df-403d-9ca5-dc3743e87923" />


### In $vi tnsnames.ora created with  tns name as “azad”. 
 
<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/4ad5b3f0-55dc-4a1e-871a-56909b9a3c81" />


### To verify this, we need to ping this tns with “azad” name.
 
<img width="940" height="179" alt="image" src="https://github.com/user-attachments/assets/b6aa6179-6030-444f-b265-cf801f092294" />


## 3. Perform DB connectivity using service name:
## 3.1 When listener is down
### Ans : lsnrctl stop listener
 
<img width="940" height="320" alt="image" src="https://github.com/user-attachments/assets/a0da55fc-a47d-4e45-bd76-564729fcfa42" />


## 3.2 When listener is up
### Lsnrctl start listener

<img width="940" height="365" alt="image" src="https://github.com/user-attachments/assets/c86d0e97-4fcd-431d-9ca8-64c97723260e" />

 
## 4. List out some ORA error if user is not able to do connectivity using service name due to listener issues?
### Ans : 
### 1. TNS-12541: TNS:no listener
### Reason: Listener is not running or not listening on the specified port/IP.

### 2. ORA-12514: TNS:listener does not currently know of service requested in connect descriptor
### Reason: Listener is running but database service is not registered with it.

### 3. ORA-12505: TNS:listener does not currently know of SID given in connect descriptor
### Reason: Using SID instead of SERVICE_NAME in tnsnames.ora, or database is not configured with that SID.

### 4. ORA-12170: TNS:Connect timeout occurred
### Reason: Network issue, firewall block, or wrong host/port.

### 5. ORA-12560: TNS:protocol adapter error
### Reason: Environment variable ORACLE_HOME or ORACLE_SID not set, or listener issue.




## 5. How to stop, start the Listener process?
### Ans : To stop listener process.
 
<img width="940" height="246" alt="image" src="https://github.com/user-attachments/assets/59fac249-7d11-43a3-8886-c0f85359d2bc" />


### To start listener process.
 
<img width="940" height="698" alt="image" src="https://github.com/user-attachments/assets/337938f2-5d33-4854-8310-549bf58df5a0" />





## 6. How to check status of listener?
### Ans : 
 
<img width="940" height="556" alt="image" src="https://github.com/user-attachments/assets/cdcf20c9-d595-44ca-ae03-e845cf4404f9" />


## 7. What command you will use to reload listener?
### Ans : 
 
<img width="940" height="268" alt="image" src="https://github.com/user-attachments/assets/be38433a-5e07-40f1-b94c-cb947e5e0ce6" />




## 8. How to check listener status from OS prompt?
### Ans : 
 
<img width="940" height="100" alt="image" src="https://github.com/user-attachments/assets/52841fd4-91ba-4c88-ace5-f85ff8735520" />


## 9. How to kill listener process (PID) from OS prompt?
### Ans : 
 
<img width="940" height="160" alt="image" src="https://github.com/user-attachments/assets/5cb5176d-65aa-4613-8527-1cf3add039e5" />


## 10. How to check listener logs?
### Ans :  
<img width="940" height="160" alt="image" src="https://github.com/user-attachments/assets/23e9892b-ee3a-4f45-a093-a53022b41f88" />

### Output looks like
 
<img width="940" height="536" alt="image" src="https://github.com/user-attachments/assets/f075727f-e999-4dc6-bc9b-012c6a9d7073" />

