I found and copied this tip from [First Zero](https://stackoverflow.com/users/735336/first-zero) and [Jay Patel](https://stackoverflow.com/users/1153551/jay-patel) on [Stack Overflow](https://stackoverflow.com/questions/8588768/how-do-i-avoid-the-specification-of-the-username-and-password-at-every-git-push). All credit to them. The version I've mostly copied, shown below is for linux OS. I tested this using an Ubuntu 20.04 LTS distribution. If your use-case differs from mine, navigate to the original thread on [Stack Overflow](https://stackoverflow.com/questions/8588768/how-do-i-avoid-the-specification-of-the-username-and-password-at-every-git-push) where [First Zero](https://stackoverflow.com/users/735336/first-zero) detailed steps taken for other operating systems and GitHub/admin configurations. 

There are just **two steps**: 
**1**.  generate an SSH key and associate it with your GitHub account.
**2**. Save the credentials locally for your future convenience. 

### (Step 1) Generate an SSH key

```
cd ~                 # navigate to home directory
ssh-keygen -t rsa    # press enter for all values
```
Assuming you are working with GitHub repository for which you have administrative privileges, go to [**settings**](https://github.com/settings/ssh) and click '**add SSH key**'. Copy the contents of your ~/.ssh/id_rsa.pub into the field labeled '**Key**'.

```
less ~/.ssh/id_rsa.pub  # then copy the contents
```

### (Step 2) Save credentials locally

`credential.helper` locally stores an unencrypted password on disk.
```
git config credential.helper store
git push https://github.com/repo.git
```

Which prompts:
```
Username for 'https://github.com': <USERNAME>
Password for 'https://USERNAME@github.com': <PASSWORD>
```

The key step:
```
git config --global credential.helper 'cache --timeout 7200'
```

7200s is used as an example. Depending on the security and protocols for the system you're working on, it may okay to cache a longer storage time.