This is an annoyance that will strike everyone who is relatively new to using `git` to pull and push to a repository when there are **multiple Github identities** involved. This is poorly documented, so here's my cheat sheet.

## The Scenario: Pushing Existing Code to New Repo

After creating the repo on Github, you can then push your existing code. 
![image](https://github.com/dsriseah/ursys/assets/11952933/b17bb43f-a33e-432f-b099-b22b1c411d4c)

You've got two options for connecting the Github upstream repo to your local git repo. 

1. **HTTPS** username/password used for **https** remote repo urls (e.g. `https://github.com/dsriseah/ursys.git`)
2. **SSH** used for **github** remote repo urls (e.g. `git@github.com:dsriseah/ursys.git`)

In the example above, I've chose **SSH**, so the instructions read:
```
git remote add origin git@github.com:dsriseah/example.git
git branch -M main
git push -u origin main
```
However, **this is probably wrong** if you are using multiple logins for Github.

### Explanation

**Mystery 1** - SSH Host Identities are the `Host` field that starts every identity block in `~/.ssh/config`
```
Host github.com
  HostName github.com
  User git
  PreferredAuthentications publickey
```
You might wonder what the difference is between "Host" and "HostName". "Host" is an _arbitrary string name_, whereas "HostName" is the actual domain name. This is oversight number one in many Git+SSH tutorials and the tooling prompts themselves.

**Mystery 2** - The SSH code string which looks like this:
```
git@github.com:dsriseah/ursys.git
    ---------- -------- ---------
    host_ident username repo
```
The `host_ident` portion that looks like a URL is the SSH Host Key mentioned in _Mystery 1_. It looks like a familiar `user@domain:path-to-repo` string but it isn't. 

**Misdirection 1** - The instructions provided by GitHub to **push existing code** to a new repo assumes you only have one stupidly-named SSH Host labeled "github.com". 



Now say you have two SSH Host Keys defined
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
NOTE: I've already [copied my public key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) into my personal Github account so I can use SSH.

**Solution - Starting Fresh** - The instructions that Github provides:
```
git remote add origin git@github.com:dsriseah/example.git
```
actually refer to the `github.com` Host in the SSH config file, not my personal github account with the Host Key `github-personal`. So the command has to be changed to
```
git remote add origin git@github-personal:dsriseah/example.git
```

**Solution - Correcting Afterwards** - If you've already got a messed-up config, you can edit `~/.git/config` yourself by changing the `url` for the remote named "origin". For example, if you have something like this in the `config` file:
```
[remote "origin"]
  url = github-dsriseah:dsriseah/example.git
  fetch = +refs/heads/*:refs/remotes/origin/*
[user]
  name = DSri Seah
  email = someone@somewhere.com
```

Change the `url` field so the first part is the SSH Host identity (`github-dsriseah`, not `github.com` which is not a domain by another SSH Host identity that just looks like one)

After that, things should start working. I don't think that the `[user]` fields are used at all for authentication, though Github might check the email to see if it matches what's in your profile. 


