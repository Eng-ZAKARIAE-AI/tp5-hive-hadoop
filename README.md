"# tp5-hive-hadoop" 


#adding hadoop-vm ssh

# Generate a new SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Start the SSH agent and add your key

eval "$(ssh-agent -s)"

## Then add your new private key to it:
ssh-add ~/.ssh/id_ed25519

## Copy your public SSH key
cat ~/.ssh/id_ed25519.pub

# Add the key to GitHub
go setting
access / ssh 
new ssh past the key and name it 



# clear ur settings
git config --global --unset user.name
git config --global --unset user.email
