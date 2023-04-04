Logging of installation and running errors

# Installation issues

## Mac OS

### GitHub cloning
1. When running '> git clone git@github.com:NeLy-EPFL/flygym.git', getting the error
> xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun

Solution: install xcode
How? Run the line 
> xcode-select --install

2. Permission denied
Getting the error:
> git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
> Please make sure you have the correct access rights
and the repository exists.

Solution: 
Depending on your setup, probably related to the definition of public and private keys. There is a detailed solutions page from GitHub [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). There are detailed pages on the left in that page to make sure you have a key, whether it works etc.

