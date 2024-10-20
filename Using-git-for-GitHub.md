Generate your SSH key

`ssh-keygen`


2. Display your public key from id_rsa.pub. Should be inside similar path `/Users/yourname/.ssh/id_rsa.pub`
```
cat .ssh/id_rsa.pub
```

Your key will look similar to this:

```

ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDm39w6o4EZa6aAyNFiiuuKASgiDomPox3i0xe/1On/xtk2o3hkmTjSOmgb85+zoDy69eHxLJy9p3Umsc5G5bmPX5RQDoBlGOwEV4/vDiyH3SpIX833PcdHBXkLFPWY/E7ENUzyQMF8lqRI8XltSjFfoZc/RsR98r8EFj3LKlKiw/P313Kb2i7mBdupCViaDQL/N6id413s1CZ85eCNasgiUJUkQO4ERuZ1sSqhzxanVY+opgyu0C+SGDTOkNQSg1XhGwRl8SJzzvziI0Md/VgsBK9s6dZsgAMmI0qDtLlBU5NZngHMKLv/aIZUc2u9xjjj6ycNf9YFGLdIYCyFcY5fBvRtE3LZG31I2Cctqt4D2Lwv3QCljoCRMoSxkCBZnV09hbkUWBhRlXEctwT7+jKmmsGsmKVHl8KMMYC9u1B/vpHf2+ICpE6v0wBRwrqvu3Z/c0YHkkyqdHtKDpR0ZEnovrjh6jZjZrQ1ddABEFEOG6+eKtABhYZv3lsPJJUM918= mollymatch@Rachaels-MacBook-Pro.local

```

3. ### SSH id_rsa.pub Key in GitHub
Paste your public key into your Github account: https://github.com/settings/keys