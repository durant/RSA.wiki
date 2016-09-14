Mac下生成RSA密钥

最近项目中使用到JSPatch热修复功能，为防止js文件被篡改，需要对原使的js文件进行签名，客户端使用时先进行验证，判断是否被篡改。而通常使用的签名方法有多种，而我选择的是RSA算法。

RSA算法基于一个十分简单的数论事实：将两个大质数相乘十分容易，但是想要对其乘积进行因式分解却极其困难，因此可以将乘积公开作为加密密钥。RSA不仅可以作为加密算法，还可以作为签名算法。RSA加密（签名）算法，需要用到rsa密钥对。RSA密钥的生成依赖于openssl，而Mac本身自带openssl库。无论是iOS，还是macOS，苹果自带了Security、CommonCrypto支持，但是在iOS和macOS上还是有区别的。iOS中没有openssl库，而macOS中有。为了让openssl生成的密钥，同时支持iOS和macOS，通过网上查找资料和不断尝试，终于找到了如下解决方法。

一、生成mac os下的rsa密钥对：

1.生成rsa私钥的方法： openssl genrsa -out rsa_private_key.pem 1024

2.生成rsa加密私钥的方法： openssl pkcs8 -topk8 -inform PEM -in rsa_private_key.pem -outform PEM –nocrypt

3.继续生成rsa公钥的方法： openssl rsa -in rsa_private_key.pem -pubout -out rsa_public_key.pem

二、生成iOS下的rsa密钥对：

在上述三个步骤的基础下，继续执行如下命令： openssl pkcs8 -topk8 -inform PEM -in rsa_private_key.pem -outform PEM -out rsa_private_key_8.pem -nocrypt

执行完以命令后，

rsa_private_key.pem 和 rsa_public_key.pem 作为macOS下的RSA密钥对； rsa_private_key_8.pem 和 rsa_public_key.pem 作为iOS下的RSA密钥对；

通过以上方法生成的RSA密钥，在macOS中加密（签名）后，得到的结果可以在iOS中解密（验证签名）。但需要注意以下几点：

1.macOS下，通过rsaprivatekey.pem 和 rsapublickey.pem生成的SecKeyRef对象时，需要将SecExternalFormat设置为kSecFormatOpenSSL；（原因暂时不知道，如果有同学知道，希望告知）

2.iOS下，由于iOS并没有openssl库，所以无法使用kSecFormatOpenSSL值生成SecKeyRef对象，请查看RSA.m文件中的addPublicKey和addPrivateKey方法；