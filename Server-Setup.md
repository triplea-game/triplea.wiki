# To add a bot

- Add a [linode server](https://linode.com)
  - See [adding a linode](adding-a-linode.md) for configuration settings
- Create a [DNS entry](https://namecheap.com)
  - account > dashboard > "manage" button > "advanced DNS" > "create 'A' record"
  - once created, it takes some minutes for the record to become active
- Update [inventory file](/infrastructure/ansible/inventory/production) to include
  the new server
- Commit & submit for PR

One day, Travis will do a production deployment automatically
on merge and deploy software to the new bot server and bring it up.

For now, run ansible deployment by-hand:

```
cd --------/triplea/infrastructure

# create a file called 'vault_password' containing the
# ansible vault password

ansible-vault view \
     --vault-password-file=vault_password \
     ansible_ssh_key.ed25519 \
  | ssh-add -

ansible-playbook \
   --vault-password-file vault_password \
   -i ansible/inventory/production \
   ansible/site.yml \
   --limit=[BOT-DNS-NAME] \
   -t bots \
   -v
```

# Ansible Public Key

Ansible needs to communicate to target servers via ssh. Locally we
have a private key that is encrypted and decrypted when ansible runs
(decryption is via ansible vault). To enable this, we need the ansible
public key to be deployed to the target server under the root users
'authorized_keys' file.

The installation of a public key to root user can be done during linode
creation from the lindoe web UI. Add this public key to your linode account
 profile (via the linode website):

> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBdU9dU02UR5MCutULVgpdT1mN6wjJOKL8sW1/ZZkdym ansible-public-key

Then, when creating a new linode, select that public key and it will added
to the root user 'authorized_keys' file.


# Adding a linode

- Login to linode.
- Select the linode size

Update the following:

Choose a distribution (typically latest ubuntu):
![choose-distribution](https://user-images.githubusercontent.com/12397753/77502467-32df8000-6e18-11ea-984f-05c1561cdd4b.png)

Select a region, spread these out with highest concentration in US and EU.
![select-region](https://user-images.githubusercontent.com/12397753/77502468-33781680-6e18-11ea-901e-904e9a2367e2.png)

Set a linode label & root password, follow naming pattern where number
jumps and we match the name to the region:

![select-label-and-password](https://user-images.githubusercontent.com/12397753/77502470-3410ad00-6e18-11ea-85b8-7bbb7e5edd67.png)

Last, select the common SSH key (if none is displayed, ask your fellow admins
and add it by clicking the 'add key' button).
![add-ssh-key](https://user-images.githubusercontent.com/12397753/77502471-3410ad00-6e18-11ea-9975-2aece671308f.png)



# Https Certificate Installation


For each domain running SSH, a CAA DNS record needs to be created (one time):

![Screenshot from 2019-11-19 13-06-13](https://user-images.githubusercontent.com/12397753/69196411-48980e00-0ae3-11ea-9130-61e1fd5368b3.png)

