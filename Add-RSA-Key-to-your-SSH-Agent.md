it is presummed that you have received 2 files
- ```hnrsa``` This is the private key which we want to add to ssh-agent
- ```hnrsa.pub``` This is the public key which we will not be using for this guide.

---

- Firstly, open terminal that supports ssh. We use git bash for this guide.
- Ensure the ssh-agent is running 
```
eval $(ssh-agent -s)
```
It should say something like this
```
Agent pid 3964
```
- Then add the ssh key by running this command
```
ssh-add /c/path/to/key/hnrsa
```
Now you can ssh the servers.