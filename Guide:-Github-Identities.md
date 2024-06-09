This is an annoyance that will strike everyone who is relatively new to using `git` to pull and push to a repository when there are **multiple Github identities** involved. This is poorly documented, so here's my cheat sheet.

A Github Identity can be your username/password or an SSH key pair. 
1. username/password is used for **https** remote repo urls (e.g. `https://github.com/dsriseah/ursys.git`)
2. SSH keys pairs are used for **github** remote repo urls (e.g. `git@github.com:dsriseah/ursys.git`)

## HTTPS PROTOCOL

In the first case, you can use [credential helpers](https://git-scm.com/doc/credential-helpers) to store your username/password pairs so you don't have to keep re-entering them every time you `push` or `pull`. You use the username/password that you use to login to Github.

## GITHUB PROTOCOL

A bad convention in Git+SSH tutorials is the conflation of **SSH Host Identities** in **Github connection URIs** like `git@github.com:dsriseah/ursys.git`. 

#### MYSTERY 1: SSH HOST IDENTITIES
SSH Host Identities are the `Host` field that starts every identity block in `~/.ssh/config`
```
Host github.com
  HostName github.com
  User git
  PreferredAuthentications publickey
```
You might wonder what the difference is between "Host" and "HostName". "Host" is an _arbitrary string_, whereas "HostName" is the actual domain name. This is oversight number one in many Git+SSH tutorials and the tooling prompts themselves.

#### MYSTERY 2: GITHUB PROTOCOL REPO URL

The second mystery comes from the provided URL when you choose to get the repo url as SSH, which looks like this:
```
git@github.com:dsriseah/ursys.git
    ---------- -------- ---------
    host_ident username repo
```
The `host_ident` portion that looks like a URL is the SSH Host Identity mentioned in _MYSTERY 1_. It looks like a familiar `user@domain:path-to-repo` string but it isn't. 

#### MYSTERY 3: GITHUB ASSUMPTIONS

Say you've created a new repo on one of your github accounts, and get this helpful screen that tells you what git commands to run to push your code into it:

![image](https://github.com/dsriseah/ursys/assets/11952933/b17bb43f-a33e-432f-b099-b22b1c411d4c)



