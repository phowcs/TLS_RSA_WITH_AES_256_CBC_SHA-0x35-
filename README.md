# TLS_RSA_WITH_AES_256_CBC_SHA-0x35-
detail in TLS_RSA_WITH_AES_256_CBC_SHA(0x35)

TLS_RSA_WITH_AES_256_CBC_SHA(0x35)，是tls1.0里面的其中一个cypher suite。本产品详细介绍了TLS_RSA_WITH_AES_256_CBC_SHA(0x35)的运作流程，涉及的主要packet，各种secret和block key的生成过程，以及最终的application data 是如何加密和解密的。

郑重声明，本产品的内容仅作学习用途。

目录：

1.tls1.0流程概述

2.tls1.0如何获取pre_master_secret

3.tls1.0如何计算master secret

4.tls1.0如何生成客户端 encrypted message

5.tls1.0如何生成服务器端 encrypted message

6.tls1.0如何生成key block

7.tls1.0如何加密 application data

8.tls1.0如何解密 application data

9.附录1_aes128_cbc_encrypt的计算概述

10.附录2_aes128_cbc_decrypt的计算概述

11.附录3_aes128_encrypt的计算概述

12.附录4_aes128_decrypt的计算概述

13.附录5_HMAC_MD5计算概述

14.附录6_HMAC_SHA_128计算概述

15.附录7_md5的计算概述

16.附录8_P_md5的计算概述

17.附录9_PRF_handler_128计算概述

18.附录10_P_sha_128的计算概述

19.附录11_sha_128的计算概述


详细内容请参考  ：https://vallenmartin.gumroad.com/l/xhtqvo56
