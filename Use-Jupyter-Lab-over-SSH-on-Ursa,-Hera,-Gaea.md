### 1. Login into Ursa/Hera/Gaea to get your `Local port`  
*If you already know your `Local port`, you can skip this step  
When you successfully log into Ursa/Hera/Gaea, you will see the following text:   
```
...
Local port 40894 forwarded to remote host.
Remote port 30894 forwarded to local host.
...
```  
Mark down your `Local port` number which will be needed in the following steps.    
NOTE: this port is to connect to Ursa/Hera/Gaea and different from the Jupyter port below.

### 2. Login into Ursa/Hera/Gaea again through port forwarding 
```
ssh -Y -L40894:localhost:40894 First.Last@gaea-mfa.fairmont.rdhpcs.noaa.gov
```  
replace `40894` with your actual local port and `First.Last` with your actual user name. 

#### 2.1 (optional) Use Jupyter in a computing node instead of a front node
Users can run a Jupyter server on a computing node.  
To do this, one will need to request a computing node as follows:
```
srun -A zrtrr -N 1 --qos batch -p hera -t 01:00:00 --pty bash -il
srun -A zrtrr -N 1 --mem=100G --qos batch -p u1-compute -t 01:00:00 --pty bash -il
```
Here, I used the debug queue (limited to 30 minutes) for a quick demonstration. You can use other queues to establish longer sessions.   
When a computing node is allocated, you will be logged on automatically. Run `hostname` and write down the output.  
In my example, the output is `h5c06`. This will be used in step 4.1

### 3. Start a Jupyter lab server on Ursa/Hera/Gaea  
#### 3.1 load the Python environment 
The pyDAmonitor provides a Python environment:  
If you haven't cloned pyDAmonitor yet, do it first:
```
git clone https://github.com/pyDAmonitor/pyDAmonitor.git
```
then:
```
cd pyDAmonitor
source ush/load_pyDAmonitor.sh
```
If you haven't installed the pyDAmonitor Jupyter kernel yet, do it now:
```
ush/install_pyDAmonitor_jupyter_kernel.sh
```
*We only need to do this kernel installation once in a lifetime on each HPC platform*

#### 3.2 Start the server 
```
cd pyDAmonitor # Make sure you are in an appropriate directory before starting the Jupyter server
               # In notebooks, we can use absolute path or make links under JupyterLab "Home" directory.
source ush/load_pyDAmonitor.sh
jupyter lab --no-browser --port=8820
```
**NOTE**:  
a) `8820` is the Jupyter Notebook server port and differs from the above `Local port`.   
b) Pick up a port number between **8820-8900**. If the given port number is not available, the system will use the next available number. Check the output for the final port number.  
c) When this command is completed successfully, it will output a URL address similar to the one below, which will be needed in step 5.
```
    Or copy and paste one of these URLs:
        http://localhost:8826/?token=95fa2d9543d9acd01e8c3c9c82ff6b2cd8df3cd341c53ad6
     or http://127.0.0.1:8826/?token=95fa2d9543d9acd01e8c3c9c82ff6b2cd8df3cd341c53ad6
```
The final allocated port number is shown in the above URL address and it may be different from your request. 

### 4. Connect to the Jupyter Lab server from your local computer  
Open another terminal, and run the following command:
```
ssh -N -f -p 40894 -L 8820:localhost:8820 First.Last@localhost
```
**NOTE**: 
a. replace `12345` with your actual local port, `8820` with your actual final Jupyter Notebook server port, and `First.Last` with your actual user name.   
b. When asked for a password, use your your Yubikey.  
b. When the command succeeds, it shows no output and gets back to the command line prompt.

#### 4.1 (optional) If you start the Jupyter server from a computing node
Run the following command from a Ursa/Hera/Gaea front node:
```
ssh -L 8820:localhost:8820 h5c06
```
where `h5c06` is the hostname of the allocated computing node from step 2.1

### 5. Open a browser and enter the URL address from step 3.2.  

NOTE: Computing nodes cannot access the internet. So if your notebook needs internet access, it will NOT work on computing nodes.