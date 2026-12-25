so basic syntax look like this:
**john --wordlist=<path to your dictionary> <hashfile name>**

to check whether it wash unhashed:
**john --show <hashfile name>**

if we have certain hash type:
**john --format=raw-<our type> --wordlist=<path to your dictionary> <hashfile name>**

also its better to check the result by mention its type:
**john --show --format=raw-<type> <hashfile name>**

about format, we cant use raw for every type, for example --format=raw-<here we can use md5 or sha256>, but sometimes with NT, bcrypt, sha512crypt,md5crypt its better to use just --format=<type>   
