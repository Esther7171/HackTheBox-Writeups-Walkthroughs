# <div align="center">[GreenHorn - HackTheBox writeup](https://www.hackthebox.com/machines/greenhorn)</div>

<div align="center">Leaking a Pluck CMS admin hash from a self-hosted Gitea repository, cracking it for a reverse shell, reusing the password to move laterally, and recovering a pixelated root password from a PDF with Depix.</div>

<div align="center"> <img alt="Difficulty: Easy" src="https://img.shields.io/badge/Difficulty-Easy-brightgreen" /> <img alt="OS: Linux" src="https://img.shields.io/badge/OS-Linux-blue" /> </div>

<p align="center"><img src="images/01-banner.png" alt="GreenHorn" width="300" /></p>

## Introduction

**GreenHorn** is an Easy Linux machine. The path starts with a **Pluck CMS** site whose source code is published in a self-hosted **Gitea** instance, where the admin password hash is sitting in `pass.php`. I crack the hash, abuse the Pluck module upload for **RCE**, reuse the cracked password to switch to the `junior` user, and finally recover the root password from a **pixelated image in a PDF** using **Depix**.

## Enumeration

Using Nmap to perform network scanning so we get info about the running services on the target machine.

```
nmap 10.10.11.25 -sV -Pn
```

<p align="center"><img src="images/02-nmap.png" alt="Nmap scan results" /></p>

There are 3 running services:

- SSH on port 22.
- HTTP on port 80.
- An unknown service on port 3000.

The OS is Ubuntu and the web server is Nginx. I tried different switches in Nmap but could not get any info on the last service running on port 3000.

## Web

As HTTP is open, let us take a look.

<p align="center"><img src="images/03-website.png" alt="GreenHorn website" /></p>

Here is the default page, and at the bottom there is an admin page.

<p align="center"><img src="images/04-pluck-admin.jpeg" alt="admin powered by pluck" /></p>

Let us navigate to the admin page. I tried the default credentials `admin:admin` to log in but that did not work. We need to figure out another way to log in.

<p align="center"><img src="images/05-pluck-login.jpeg" alt="Pluck login, password incorrect" /></p>

## Gitea Source Code Leak

On the default page there is a Git service running, so we can access it. Let us take a try.

```
http://greenhorn.htb:3000
```

<p align="center"><img src="images/06-gitea.jpeg" alt="Gitea landing page" /></p>

In the Explore option there is a repository.

<p align="center"><img src="images/07-gitea-repos.jpeg" alt="Gitea repositories" /></p>

As I am searching for something useful inside the repo, I found it. Just go to the `data` directory.

<p align="center"><img src="images/08-repo-files.jpeg" alt="Repository file listing" /></p>

Inside `data` there is a `settings` directory.

<p align="center"><img src="images/09-data-dir.jpeg" alt="data directory" /></p>

<p align="center"><img src="images/10-settings-dir.jpeg" alt="settings directory" /></p>

Here we can see `pass.php`, which holds the hash of the admin panel.

<p align="center"><img src="images/11-passphp-hash.png" alt="pass.php admin hash" /></p>

```
d5443aef1b64544f3685bf112f6c405218c573c7279a831b1fe9612e3a4d770486743c5580556c0d838b51749de15530f87fb793afdcc689b6b39024d7790163
```

But we need to crack this hash in order to get admin access.

## Cracking the Hash

Let us take the help of CrackStation to crack this hash.

```
https://crackstation.net/
```

<p align="center"><img src="images/12-crackstation.jpeg" alt="CrackStation result" /></p>

Our password is **iloveyou1** for the admin panel. Let us log in.

<p align="center"><img src="images/13-pluck-start.jpeg" alt="Pluck admin panel" /></p>

I got logged in.

## Gaining a Shell

As the version is given, I searched for it and found out it has an RCE. We can upload a shell by installing a module in `.zip` format.

I am using the pentestmonkey reverse shell.

```
https://github.com/pentestmonkey/php-reverse-shell
```

Configure it: open any text editor and change the IP to yours.

<p align="center"><img src="images/14-revshell-config.png" alt="Reverse shell configuration" /></p>

After setting up the reverse shell, open the admin panel and go to Options.

<p align="center"><img src="images/15-options-menu.jpeg" alt="Pluck options menu" /></p>

In Options > Module settings > Install modules, tap on Install modules.

<p align="center"><img src="images/16-manage-modules.png" alt="Manage modules" /></p>

<p align="center"><img src="images/17-install-modules.jpeg" alt="Install modules" /></p>

Open a terminal and start netcat to listen for the incoming connection (1234 is the default port).

```
nc -lnvp 1234
```

Here is a catch: we need to zip the reverse shell before uploading it.

<p align="center"><img src="images/18-zip-archive.jpeg" alt="Create compressed archive" /></p>

Let us upload it.

<p align="center"><img src="images/19-upload-zip.jpeg" alt="Uploading the module zip" /></p>

Here we go. We have 2 users in the home directory: `git` and `junior`. We do not have permission to access the `git` directory, but we can access the `junior` directory. In `junior` I got `user.txt`, but we do not have permission to read it as `www-data`.

<p align="center"><img src="images/20-www-data-shell.png" alt="Reverse shell as www-data" /></p>

<p align="center"><img src="images/21-junior-dir.png" alt="junior home directory" /></p>

## Lateral Movement to junior

First of all, let us make the shell stable.

```
python3 -c 'import pty;pty.spawn("/bin/bash")'
```

Right now I am `www-data`. Let us try to switch to `junior`. Maybe `junior` reuses the admin password.

```
su junior
```

<p align="center"><img src="images/22-su-junior.png" alt="Switching to junior" /></p>

The password worked. The user `junior` password is `iloveyou1`. Let us read `user.txt`.

<p align="center"><img src="images/23-user-flag.png" alt="User flag" /></p>

```
17c73f2beac97f102f9a64e6583e4a1f
```

We got our first flag successfully.

## Privilege Escalation

I tried to check, but `junior` cannot use sudo.

<p align="center"><img src="images/24-sudo-l.png" alt="junior cannot run sudo" /></p>

There is a PDF in the home directory, so let us read it. Maybe we can find something useful here. To download it, I open a Python server on the target system.

```
python3 -m http.server 3333
```

<p align="center"><img src="images/25-http-server.png" alt="Python HTTP server" /></p>

Let us download this PDF to our system.

```
wget http://10.10.11.25:3333/'Using OpenVAS.pdf'
```

<p align="center"><img src="images/26-wget-pdf.png" alt="Downloading the PDF" /></p>

## Recovering the Root Password

Here is the PDF. It contains the password for root, but it is pixelated, so we need to recover it.

<p align="center"><img src="images/27-openvas-letter.jpeg" alt="OpenVAS PDF with pixelated password" /></p>

First I extract the image from the PDF. Just go to the PDF24 tools, select Extract PDF Images, and drag and drop the file.

```
https://tools.pdf24.org/en/
```

<p align="center"><img src="images/28-pdf24.jpeg" alt="PDF24 tools" /></p>

<p align="center"><img src="images/29-extract-images.jpeg" alt="Extract PDF images" /></p>

Download it. It is a zip file, so we need to unzip it.

<p align="center"><img src="images/30-unzip.jpeg" alt="Unzipping the extracted image" /></p>

Here is our PNG. Now we need to depixelate it using a GitHub tool.

```
git clone https://github.com/spipm/Depix
cd Depix
```

<p align="center"><img src="images/31-depix-clone.png" alt="Cloning Depix" /></p>

Let us run it.

```
python3 depix.py -p 0.png -s images/searchimages/debruinseq_notepad_Windows10_closeAndSpaced.png -o new.png
```

- `-p` : the pixelated PNG
- `-s` : the search image
- `-o` : the output

<p align="center"><img src="images/32-depix-run.png" alt="Running Depix" /></p>

Here is our root password.

```
sidefromsidetheothersidesidefromsidetheotherside
```

## Root

So we have the password for root as well. Let us log in.

```
su root
```

<p align="center"><img src="images/33-su-root.png" alt="Switching to root" /></p>

Here is our `root.txt`.

<p align="center"><img src="images/34-root-flag.png" alt="Root flag" /></p>

```
29be062738a3138d1667e32bb8f40dca
```

<p align="center"><img src="images/35-pwned.jpeg" alt="GreenHorn has been Pwned" /></p>

## Tools and Exploits Used

- [pentestmonkey php-reverse-shell](https://github.com/pentestmonkey/php-reverse-shell)
- [Depix (depixelate pixelated screenshots)](https://github.com/spipm/Depix)
- CrackStation and PDF24 Tools
