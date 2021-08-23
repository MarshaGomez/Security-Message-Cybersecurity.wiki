# Introduction 
On this section we show you the principal configuration we apply for the generation of the Certification, Public Key, Private Key and Session Key.

## Certificate Generation

* We need a trusted third entity called certification authority (CA).
* Everyone trusts the CA.
* Everyone knows the CA's public key.
* For the creation of the Certification Authority, we use SimpleAuthority CA with the following context configuration:

    * **Common Name**: SecurityMessageCybersecurity
    * **Organizational Unit**: Certification Authority
    * **Organization**: FOC
    * **Country**: Italy
    * **Certification Validity**: 10 years
    * **Password:** root



<img src="https://github.com/MarshaGomez/Security-Message-Cybersecurity/blob/main/Documentation/img/SimpleAuthorityCA.PNG" width="50%" height="50%" />

