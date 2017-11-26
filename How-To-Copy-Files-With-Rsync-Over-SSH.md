### Step 1 - Setup public SSH keys

On our origin server, we will generate public SSH keys with no password:
```
ssh-keygen -f ~/.ssh/id_rsa -q -P ""
cat ~/.ssh/id_rsa.pub
```
This is our public SSH key that can be placed on other hosts to give us access:

``` AAAAB3NzaC1yc2EAAAADAQABAAABAQDMkX6Bi+v2r3ROohObwHdJruaqDL66j6x9tnRNxj6iPfxIBsb2WNI7ygj5GtbtA1rsBLNguN0RiBaRHWgMHFqgT/dvLKodpHaYBXSefkHtgZsSMFDUdVnSiHxhoxzz0oFMEImVTKAZuoEQ430QP4zzvv4EJezS+TjFc/tzI7LNqRivBtXe/kxNCqe3oj904yQYyKYWKBVtk/HZ30dEvQ9whxGoPVwAmAhY/BiEmtmoZreFoxAI4EXF77PRswf2tDdRB8WPfIqmmny2d8Sznzr39HmJ2IzVq0KZ52cSZSrx/OKC82chByUdi8qt7HwNg2//dARscM2RmRGv5smddtHp
```
Copy this key to your clipboard and login to your destination server.

Place this SSH key into your ~/.ssh/authorized_keys file:

If your SSH folder does not exist, create it manually:
```
mkdir ~/.ssh
chmod 0700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 0644 ~/.ssh/authorized_keys
```
### Step 2 - Rsync files over

Rsync is a great utility, as it allows you, among many other things, to copy files recursively with compression, and over an encrypted channel.

We will copy a file from our origin server (10.0.3.10) in /root/bigfile.txt over to our destination server (IP: 10.0.3.11) and save it in /root/bigfile.txt as well.

Login on 10.0.3.10 and rsync the file over to 10.0.3.11:
```
rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress /root/bigfile.txt 10.0.3.10:/jagho_usr/
```
If you are using a different user, for example "username" then you would have to append it in front of destination server. Make sure to have your public key in that user's ~/.ssh/authorized_keys file:
```
rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress /root/bigfile.txt jagho_usr@10.0.3.11:/
```
The SSH options are useful to keep Rsync quiet and not prompting everytime you connect to a new server.

Verify that you have received the file on destination server (10.0.3.11):
```
ls -la /root/bigfile.txt
```
And you are all done!