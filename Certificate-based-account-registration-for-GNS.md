Prerequisites: `openssl`, `keytool`, `bash`,`ant`

#### Getting a certificate : 

For requesting a certificate from a name certifying service user need to provide a public key and the name associated with it.

#### Creating a public, private key pair :

Get create_public_private_pair.sh from https://drive.google.com/file/d/0B4QNGl-u8a2QSFVvaDU2Wmx4Q00/view

Use that script to generate public and private key pair.

`chmod +x create_public_private_pair.sh`

`./create_public_private_pair.sh`

This would generate public key (public_key.pem) , private key (private_key.pem) in the same directory.

Get the certificate using the public key generated earlier by filling the form at http://ec2-54-191-10-183.us-west-2.compute.amazonaws.com:8080/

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

`keytool -delete -alias <alias_name> -keystore conf/trustStore.jks`

### Steps for certificate based account registration:

We could use command line gns client for certificate based registration.

`bin/cli.sh`

After starting the cli client you should see a prompt like this

```
 GNS Client Version: 1.19.13_build48 
 Connected to GNS.
 GNS CLI - Connected to GNS>
 ```
We could register the account using certificate (received over mail), private key(which we generated earlier). 

```
GNS CLI - Support of GNS>  account_create_with_certificate "<path_to_certificate_file>" "<path_to private_key>" "password"

```
This would create the GUID with the subject name given in the certificate.

Verifying the account creation : 

We could use any of the commands like key_lookup, guid_use for verifying the account creation.

```
GNS CLI - Support of GNS> key_lookup "My Gns Name"
My Gns Name public key is 30820122300D06092A864886F70D01010105000382010F003082010A0282010100CFD2247580A4A35661874B10EE6A6B2F00D00F04E75E59<string trimmed>
```



