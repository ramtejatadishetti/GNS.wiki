Prerequisites: `openssl`, `keytool`, `bash`,`ant`

#### Getting a certificate : 

For requesting a certificate from a name certifying service user need to provide a public key and the name associated with it.

#### Creating a public, private key pair :

Get create_public_private_pair.sh from https://drive.google.com/file/d/0B4QNGl-u8a2QSFVvaDU2Wmx4Q00/view

Use that script to generate public and private key pair.

`chmod +x create_public_private_pair.sh`

`./create_public_private_pair.sh`

This would generate public key (public_key.pem) , private key (private_key.pem) in the same directory.

Get the certificate using the public key generated earlier by filling the form at http://ec2-54-186-156-11.us-west-2.compute.amazonaws.com/

Currently name allocation  is done on first-come-first-serve basis. If there is already a name registered with the name provided in form, user is requested to refill the form with new name. After filling the form , certificate is mailed to the user using the mail-address given in form.

### Running GNS Server
#### Clone the latest version of GNS
`git clone https://github.com/ramtejatadishetti/GNS.git`

Build and run the latest version.

`cd gns`

`ant`

`bin/gpServer.sh restart all`

Inorder to validate the certificates issued by a name certifying service, name certifying service itself should be added as trusted CA to the trust store of validating party.

Currently GNS Server uses `conf/trustStore.jks` as the key store for storing certificates trusted by GNS server. So the certificate of issuing authority (name certifying service in our case) should be added as trust store of GNS `conf/trustStore.jks` .

#### Steps for adding a trusted CA to certificate trust store of GNS:
 
Each certificate is added to truststore by giving an unique name, alias. After which any operation on the certificates is done by using this alias.
 
Add the trusted ca using the key tool.

`keytool -import -trustcacerts -file <path_to_ca_certficate> -alias <alias_name> -keystore conf/trustStore.jks`

You will be prompted for keystore password and confirmation to add the certificate into truststore.

#### Steps for deleting a trusted CA from a certificate trust store :

`keytool -delete -alias <alias_name> -keystore <trustStoreFile>`

### Steps for certificate based account registration:

We use command line gns client for certificate based registration.

`bin/cli.sh`

`GNS Commandline Prompt> account_create_with_certificate <certificate_received_over mail> <private_key_generated earlier> <user_defined_password>`

This would create the GUID with the subject name given in the certificate.
