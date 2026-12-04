generate the token

```
ssh-keygen
```

go the generated file 
```
ls -la

cd .ssh/

ls
```

```
eval "$(ssh-agent -s )"

ls

ssh-add ~/.ssh/id_rsa

cat id_rsa.pub

--copy the key 

Then add into the github account

```

github profile -> setting -> ssh and gpg keys -> new ssh key -> paste the public key here.
