#### Requirements :
openssl, keytool

#### Creating a public, private key pair :

Use create_public_private_pair.sh to generate public and private key pair.

`./create_public_private_pair.sh`

This would generate public key (public_key.pem) , private key (private_key.pem) in the same directory

#### Clone the latest version of GNS
`$git clone https://github.com/ramtejatadishetti/GNS.git`

#### Steps for adding a trusted CA to certificate trust store :

Add the trusted ca using key tool.

`$keytool -import -trustcacerts -file <path_to_ca_crt> -alias <alias_name> -keystore <trustStoreFile>`

You will be prompted for keystore password and confirmation to add the certificate into truststore.

#### Steps for deleting a trusted CA from a certificate trust store :

`$keytool -delete -alias <alias_name> -keystore <trustStoreFile>`
