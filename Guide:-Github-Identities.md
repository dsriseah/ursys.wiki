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

The instructions to **push existing code to github** at the bottom read:
```
git remote add origin git@github.com:dsriseah/example.git
git branch -M main
git push -u origin main
```
Now, this has a big presumption that **you only have one github identity** in your `~/.ssh/config` that is named `github.com`. If you have multiple accounts, that's highly unlikely. For example, you might have two defined like this:
```
# --- Sourcetree Generated ---
Host github.com
  HostName github.com
  User blah
  ... credentials ...

# --- created manually ---
Host github-personal
  HostName github.com
  User git
  ... credentials ...
```
Say I want to use my personal Github account, and I've already [copied my public key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) into my personal Github account. 

The instructions that Github provides:
```
git remote add origin git@github.com:dsriseah/example.git
```
actually refer to the `github.com` Host in the SSH config file, not my personal github account, so it has to be changed to:
```
git remote add origin git@github-personal:dsriseah/example.git
```
## Correcting Identity

If you're getting stupid errors about repo access, you just have to change the remote config in the `.git/config` inside your repo folder. For example, if you have something like this...
```
[remote "origin"]
  url = github-dsriseah:dsriseah/example.git
  fetch = +refs/heads/*:refs/remotes/origin/*
[user]
  name = DSri Seah
  email = someone@somewhere.com
```
...you would change the `url` field so the first part is the SSH Host identity (`github-dsriseah`, not `github.com` which is not a domain by another SSH Host identity that just looks like one)

After that, things should start working. I don't think that the `[user]` fields are used at all for authentication, though Github might check the email to see if it matches what's in your profile. 