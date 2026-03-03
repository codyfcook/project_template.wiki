## Getting started with Yale servers

[Here](https://docs.ycrc.yale.edu/clusters-at-yale/) you can find documentation on the HPC clusters from the Yale Center for Research Computing (YCRC). Recommend to read the "Getting Started" tab.

## Setting up VS Code access

There are several ways to use Visual Studio Code with the YCRC clusters, depending on your specific application and/or preferences. However, the preferred method as of September 2025 is to set up SSH tunneling to run VS Code Server on a cluster node (as opposed to a login node which has fewer compute resources and unstable connections if used for purposes other than login). Using this method, you interact with the server through VS Code on your local machine and set it up to remotely connect with YCRC clusters using an 'SSH tunnel'. This is accomplished with a batch script that starts up a VS Code server on a compute cluster node; you can then connect to the server with your VS Code app on your local machine (i.e., your laptop).

Below are the steps to set up access. Steps 1 and 2 are to be complete on your local machine, and most of step 3 is completed via the terminal once your ssh connection is established to the server.
1. First set up a basic ssh connection to the cluster following the instructions [here](https://docs.ycrc.yale.edu/clusters-at-yale/access/ssh/).
2. Next follow the instructions [here](https://docs.ycrc.yale.edu/clusters-at-yale/access/advanced-config/) to set up a advanced ssh connection. This will streamline your login process.
3. Lastly, via the terminal connected to the cluster follow the steps [here](https://docs.ycrc.yale.edu/clusters-at-yale/access/ood-vscode/) under "Setting up SSH tunneling to run VS Code Server on a cluster node". When creating your `vscode_slurm.sh` file, you may want to change `#SBATCH --mem=10G` to `#SBATCH --mem=100G` or higher. To complete the connection in VS code, you will need the extension "Remote - tunnels", which is downloadable within the app. 

After that's set up, here's the typical process you will take to connect:
1. Open terminal and run the following commands
```bash
ssh bouchet # Connects to server
sbatch 'vscode_slurm.sh' # Requests the compute node
squeue --me # Checks the status of your compute nodes. You should see the job you just began.
nano vscode_slurm.txt # Opens up the txt file so you can authenticate. Go to the website and enter the code in the txt file to complete authentication. Ctrl+X closes nano.
```

2. Open VS code and connect to your compute node via the remote explorer icon.
3. Develop!
4. Your job will end automatically after 24 hours (based on the batch file), however, cancelling early can free up resources for others if you are finished. Use the following code in the terminal to cancel your job.

```bash
squeue --me # Find your JOBID
scancel [your JOBID] # Cancels your job
```

NOTE: Remote Tunnel is **not permitted on Milgram** due to security requirements. See other options [here](https://docs.ycrc.yale.edu/clusters-at-yale/access/ood-vscode/#code-server).

## DVC

On Milgram, the SSL (Secure Sockets Layer) connections may fail when using DVC. Adding this code to your ~/.bashrc file should fix the issue by pointing any programs run from the command line to the correct location.

```bash
export SSL_CERT_FILE=/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```

Restart your terminal after to apply the change.

## Other resources

YCRC has virtual drop in office hours Wednesdays 11am-12pm and Thursdays 2-3pm. A support person can help you 1:1 resolve any issues (very helpful!). See their calendar [here](https://research.computing.yale.edu/training-events) to access the Zoom link and see other events.
