My testing instance is a Digital Ocean 4GB Ubuntu Droplet. This is an unmanaged bareUbuntu install, so I have to do a bunch of stuff to make it reachable by the outside world. Setting up this access is done from the Digital Ocean control panel via their website, as this provides root login via their console tool. 

Note: I've already executed these commands on the freshly created server:
```
sudo apt update
sudo apt upgrade
adduser dsri
usermod -aG sudo dsri
```
which makes sure my Ubuntu instance is up-to-date, and I have a user named `dsri` that is part of the superuser group so I can use `sudo` to execute privileged commands.



## 1. Making the Droplet Reachable

Do this in the DO Control Panel under **Networking**, and point subdomains to specific droplets. For example, I've pointed the `ursys.dsri.xyz` domain to my Ubuntu droplet using the DO Control Panel. The domain's nameservers are set to `ns1.digitalocean.com`, etc so this works.

At minimum, I need to setup various services. So far, we only have SSH installed and a superuser `dsri` created. These following steps are roughly in the order that makes sense, building on previous steps.

## 2. Setting up NGINX Web Server

From [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04#step-1-installing-nginx), modified for use from the Digital Ocean root console.
```
apt install nginx
ufw app list            # lists all ufw apps to configure
ufw allow 'Nginx Full'  # updates firewall rules
ufw allow 'OpenSSH'     # make sure ssh is allowed too
ufw status              # shows that ufw is inactive
```
**IMPORTANT**: `ufw` is **INACTIVE** because we want to double-check that everything is working before turning on the firewall.

Next, check that `nginx` daemon is running, and then retrieve the public address of the droplet
```
systemctl status nginx         # shows me it's running
curl -4 icanhazip.com          # shows me my public IPv4 address (e.g. 165.22.37.153)
# browse to ip address in Chrome or something to see 'Welcome to nginx!' page
```

> [!TIP]
> Here's the list of **systemctl** commands:
> `stop` `start` `restart` `reload` `disable` `enable`

Here the host files will be in 'ursys_dsri_xyz/html', with permissions set correctly. Make sure who are logged in at the superuser, not root (use `whoami` to see). Also not that `chown` is on `/html` and `chmod` is not below!
```
mkdir -p /var/www/ursys_dsri_xyz/html
chown -R dsri:dsri /var/www/ursys_dsri_xyz/html
chmod -R 755 /var/www/ursys_dsri_xyz
```
Create a default index file. It won't be visible yet...
```
nano /var/www/ursys_dsri_xyz/html/index.html 
```

Now we have to also set up a **nginx server block** for the specific host. First, set up where the files should be served from. From [Step 5](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04#step-5-setting-up-server-blocks-recommended) of the tutorial:

```
cd /etc/nginx/sites-available
sudo nano ursys_dsri_xyz    # create new file
```
Enter into the file:
```
server {
    listen 80;
    listen [::]:80;

    root /var/www/ursys_dsri_xyz/html;
    index index.html index.htm;

    server_name ursys.dsri.xyz;

    location / {
        try_files $uri $uri/ =404;
    }
}
```
Quit, then...
```
ln -s /etc/nginx/sites-available/ursys_dsri_xyz /etc/nginx/sites-enabled/
nano /etc/nginx/nginx.conf   # uncomment server_names_hash_bucket_size 64
nginx -t   # test rules
```
If everything looks good:
```
sudo systemctl restart nginx   
```
Browse to the website and you should see that your index file being served for the domain. If you go directly to the IP address, you should see the default nginx greeting that's stored in `/var/www` (see the nginx conf default server)



## 3. Setting up HTTPS with SSL Certificate from Let's Encrypt

There's another [DO tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04) on setting up nginx with let's encrypt. Basically make sure these preequisites are already set:

- sudo-enables non-root user
- registered domain name
- dns record set up for server
- nginx installed
- server block for domain installed
- check server block domain name
- check ufw allow 'Nginx Full'
- check ufw allow 'OpenSSH' (just to make sure we can still login)

We've already done all that, so next we just install the **Let's Encrypt CertBot** that handles the certification acquisition and renewal proces.

Still as root via the DO Control Panel, run these two lines:
```
apt install certbot python3-certbot-nginx
certbot --nginx -v -d ursys.dsri.xyz   # can include multiple -d options
```
(alternate manual setup to investigate later: `certbot certonly --manual --preferred-challenges dns -d '*.dsri.xyz' -d dsri.xyz.com
`)

You'll see output like:
```
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator nginx, Installer nginx
Enter email address (used for urgent renewal and security notices)
 (Enter 'c' to cancel): david@davidseah.com 

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.3-September-21-2022.pdf. You must
agree in order to register with the ACME server. Do you agree?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: Y

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Would you be willing, once your first certificate is successfully issued, to
share your email address with the Electronic Frontier Foundation, a founding
partner of the Let's Encrypt project and the non-profit organization that
develops Certbot? We'd like to send you email about our work encrypting the web,
EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: N
Account registered.
Requesting a certificate for ursys.dsri.xyz
Performing the following challenges:
http-01 challenge for ursys.dsri.xyz
Waiting for verification...
Cleaning up challenges

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/ursys.dsri.xyz/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/ursys.dsri.xyz/privkey.pem
This certificate expires on 2024-06-20.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Deploying Certificate to VirtualHost /etc/nginx/sites-enabled/ursys_dsri_xyz
Successfully deployed certificate for nc.dsri.xyz to /etc/nginx/sites-enabled/ursys_dsri_xyz
Redirecting all traffic on port 80 to ssl in /etc/nginx/sites-enabled/ursys_dsri_xyz
Congratulations! You have successfully enabled HTTPS on https://ursys.dsri.xyz

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
If you like Certbot, please consider supporting our work by:
 * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
 * Donating to EFF:                    https://eff.org/donate-le
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```
Then, test that **certbot** will autorenew
```
sudo systemctl status certbot.timer
```
Then test that it would work with
```
sudo certbot renew --dry-run
```
Hooray! Incidentally, the serverblock definition has now being annotated with certbot additions that makes this all work. Try `more /etc/nginx/sites-available/ursys_dsri_xyz` to see what's been added.



## 4. Setting up SSH Access Key Pairs for User

So far we've been relying on Digital Ocean's console from the control panel, but we'd like to SSH from our own terminal on the local dev machine. This involves creating an **ssh key pair** on the machine that I want to login *from*, and then copying the public part of the key pair to the DO Droplet. 

Here's the instructions from [Setting up SSH Keys](https://davidseah.com/2007/02/other-optimizations-for-the-media-temple-dv-base/) from DO, on which this is based:

First generate a key pair if you don't already have one. On your Mac:
```
ssh-keygen -t ed25519  # generate key pair identity
```
Make sure you use a name like `do-nyc1.ed25519` for the pair, which will live in your `~/.ssh` directory. **Don't overwrite the existing `id_rsa` identitiy!!!** which is the default.

Next, you have to add a new ssh identity to your `~/.ssh/config` file, somethiing like this:
```
Host do-nyc1
  HostName somehost.domain.com
  User dsri
  PubkeyAuthentication yes
  IdentitiesOnly yes
  IdentityFile ~/.ssh/do_nyc1_ed25519
  UseKeychain yes
  AddKeysToAgent yes
```
> [!NOTE]
> Securely back-up your keys in case you have to change computers or restore the operating system. If you lose the two key files, you will lose access to any systems you used with with!

After updating the `config` you'll reload the configuration (this is Apple specific):
```
ssh-add -K ~/.ssh/keyfile   # this is an Apple thing
ssh-add -D                  # reload ssh agent with updated config
```

On the server, you'll want to append the contents of the ***Public*** key to the server's `~/dsri/.ssh/authorized_keys` file. This public key ends with `.pub`, so in this example it would be in the `~/.ssh/do_nyc1_ed25519.pub` file.

To [upload the public key](https://docs.digitalocean.com/products/droplets/how-to/add-ssh-keys/to-existing-droplet/#with-ssh-copy-id):
```
ssh-copy-id -i ~/.ssh/publickey dsri@host
```
> [!NOTE]
> in the `.ssh/config` file, the `Host` field is what matches as `user@host`, _not_ `HostName`. For example, if you had two different user names on the same server, you would define two entries with `Host server-alice HostNme server.com` and `Host server-bob HostName server.com` and login with ssh with `ssh alice@server-alice`

After you do that, you should be able to connect to the host with
```
ssh dsri@host
```
Where `host` is one of the `Host` fields in your `.ssh/config` file.

> [!NOTE]  
> If there is an issue connecting with the server, it may be because an obsolete version of SHA1 is not allowed by MacOS. The workaround is not to use the default `ssh-keygen` command, but to use a different cipher system `-t ed25519` as shown above. See [this superuser comment](https://superuser.com/a/1749365)



## 5. Configuring VSCode for Remote Editing

Using [DO Guide to setting up VSCode for Remote-SSH](https://davidseah.com/2007/02/other-optimizations-for-the-media-temple-dv-base/)...

First...
* open vscode
* make sure "Remote-SSH" extension is installed
* cmd-shift-p "Remote-SSH: Connect to Host"

You'll be presented with a list of hosts that are pulled from your `.ssh/config` file. You should be able to just select it.

Now, you can open the folder! If there's a workspace select that!



## Appendix: Enabling the Firewall



