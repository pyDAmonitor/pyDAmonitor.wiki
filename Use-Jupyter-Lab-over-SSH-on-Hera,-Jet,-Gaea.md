### 1. Login into Hera/Jet to get your `Local port`  
*If you already know your `Local port`, you can skip this step  
When you successfully log into Hera/Jet, you will see the following text:   
```
...
Local port 40894 forwarded to remote host.
Remote port 30894 forwarded to local host.
...
```  
Mark down your `Local port` number which will be needed in the following steps.    

### 2. Login into Hera/Jet again through port forwarding 
```
ssh -Y -L40894:localhost:40894 First.Last@gaea-rsa.boulder.rdhpcs.noaa.gov
```  
replace `40894` with your actual local port and `First.Last` with your actual user name. 

### 3. Start a Jupyter lab server on Hera/Jet/Gaea  
#### 3.1 load the Python environment 
The pyDAmonitor provides a bokeh Python environment:  
If you haven't cloned pyDAmonitor yet, do it first:
```
git clone https://github.com/NOAA-GSL/pyDAmonitor.git
```
then:
```
cd pyDAmonitor
source ush/load_bokeh.sh
```
If you haven't installed the bokeh Jupyter kernel yet, do it now:
```
ush/install_bokeh_jupyter_kernel.sh
```
*We only need to do this installation once in a lifetime on each HPC platform*

#### 3.2 Start the server 
```
cd pyDAmonitor
source ush/load_bokeh.sh
jupyter lab --no-browser --port=8800
```
**NOTE**:  
a) `8800` is the Jupyter Notebook server port and differs from the above `Local port`.   
b) Pick up a port number between **8800-8900**. If the given port number is not available, the system will use the next available number. Check the output for the final port number.
c) When this command is completed successfully, it will output a URL address similar to the one below, which will be needed in step 5.
```
    Or copy and paste one of these URLs:
        http://localhost:8806/?token=95fa2d9543d9acd01e8c3c9c82ff6b2cd8df3cd341c53ad6
     or http://127.0.0.1:8806/?token=95fa2d9543d9acd01e8c3c9c82ff6b2cd8df3cd341c53ad6
```

### 4. Connect to the Jupyter Lab server from your local computer  
Open another terminal, and run the following command:
```
ssh -N -f -p 40894 -L 8800:localhost:8800 First.Last@localhost
```
**NOTE**: 
a. replace `12345` with your actual local port, `8800` with your actual Jupyter Notebook server port, and `First.Last` with your actual user name.   
b. When asked for a password, use your RDHPCS RSA token password.  
b. When the command succeeds, it shows no output and gets back to the command line prompt.

### 5. Open a browser and enter the URL address from step 3.2.