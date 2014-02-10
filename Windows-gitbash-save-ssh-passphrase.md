Using the gitbash to work with git can be much fun.
Using ssh can make thinks easier, exspecially when the passphrase is stored.

# requierements
* ssh-key-pair
* ssh public key uploaded in github-account
* gitbash

# Edit .bashrc
open gitbash and open the editor with:
```
vim ~/.bashrc 
```

add the folowing lines:
```
#use fix path for SSH_AUTH_SOCK so it works with different platforms
export SSH_AUTH_SOCK="$TEMP/ssh_agent_socket"

ps | grep ssh-agent > /dev/null
RUNNING=$?;

if [ "$RUNNING" -eq "1" ] 
then
# ssh-agent is not yet running
    eval `ssh-agent -a $SSH_AUTH_SOCK`
    ssh-add
else
# ssh-agent is already running
    ssh-add 
fi
	
```

save and reopen gitbash
 nice you're done!