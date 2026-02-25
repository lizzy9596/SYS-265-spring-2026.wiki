## Git and Linux SSH Script

To start I used the following commands on docker01 to install git:

`sudo apt install git-all`

Then to clone my repository I ran these commands:
 1. Generate SSH key 
ssh-keygen -t ed25519 -C "your_email@example.com"

2. Start SSH agent
eval "$(ssh-agent -s)"

3. Add private key to agent
ssh-add ~/.ssh/id_ed25519

4. Copy public key 
cat ~/.ssh/id_ed25519.pub

5. Clone repository using SSH
git clone git@github.com:username/repository.git

Make sure to create a directory structure (example below):

