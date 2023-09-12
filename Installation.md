# How to setup and run the kick self hosted streaming bot

- Id recommend to use [chocolatey](https://chocolatey.org/) as it will make installing the programs easier.
Using this we can download python and git from it all in 1 place 

- If you would like the ability to use !sound, please download [ffpmeg](https://ffmpeg.org/) and add to path or place 'ffplay.exe' in the same directory

1. Download and install: python 3.11 or later and git
2. Download the [Latest code](https://github.com/VaatiTheMinish/Kick-Streaming-Bot/archive/refs/heads/main.zip)
3. Extract the zip to a folder 
4. **For Windows 10:**

- Shift right-click in the directory, making sure no files are selected.
- Click 'Open PowerShell window here'.

4. **For Windows 11:**
- Right-click in the folder.
- Click 'Terminal'.

5. run the command 'python launcher.py' 
6. In the manu that opens, if there is a update for now we can ignore the message by hitting 'N' or just pressing enter. When we are in the main menu, we will want to press 1 to run setup

7. Once we are in the setup we will need to press 'y' to recreate the credentials for both credentials and database,

8. It will ask for your channel, the bots credentials, and the database string and name
- Enter your channel - Here you will put your channel you want the bot to be on (Make sure to use the username from the url as kick is weird with - and _)
- Enter Bot's Email: - Put the email used to login to the bot here
- Enter Bot's Password: - Put the password used to log into the bot

When we get to this part please follow [Database setup guide](https://github.com/VaatiTheMinish/Kick-Streaming-Bot/wiki/Installation#how-to-setup-and-connect-to-the-database), then come back to this step
- Enter MongoDB Connection String: Paste the connection string provided, make sure to change the values
- Enter MongoDB Database name: this is the <database> value in the connection string

After this completes, the bot will finish the setup script and take you back to the main menu

9. We need to run the bypass script to allow the bot to connect. so we will press '3'
A new window will open and we will wait for it to display 'starting'. Once that is running, leave the window open

10. We can now run the bot press '2' on the main menu

# How to setup and connect to the database

## Step 1: Sign Up for MongoDB Atlas

1. Go to the [MongoDB Atlas website](https://www.mongodb.com/cloud/atlas).

2. Click the "Get started free" button or "Try Free" to begin the sign-up process.

3. Log in or create a MongoDB account if you don't have one.

## Step 2: Choose a Cluster Configuration

1. After logging in, click the "Build a New Cluster" button.

2. Select a cloud provider (e.g., AWS, Azure, or Google Cloud) for your cluster. Choose "Shared" for a free option.

3. Choose a region for the cluster based on your target audience or location.

4. Configure cluster settings (use default settings for now).

5. Click the "Create Cluster" button to provision your cluster.

## Step 3: Whitelist IP Addresses

1. In the Atlas dashboard, click on "Security" in the left sidebar.

2. Under the "IP Whitelist" tab, click "Add IP Address" to specify allowed IP addresses.

3. Add your current IP address for development or use `0.0.0.0/0` to allow access from any IP address (not recommended for production).

## Step 4: Create a Database User

1. In the "Security" section, click on "Database Access."

2. Click "Add New Database User."

3. Enter a username and a strong password.

4. Assign appropriate database privileges, such as "Atlas Admin" or "Read and Write to Any Database."

5. Click "Add User" to create the database user.

## Step 5: Connect to Your Cluster

1. In the Atlas dashboard, click on "Clusters" in the left sidebar.

2. Find your cluster and click "Connect."

3. Choose "Connect Your Application."

4. Copy the connection string provided, replacing `<username>`, `<password>`, `<clustername>`, and `<database>` with your actual credentials and details:

