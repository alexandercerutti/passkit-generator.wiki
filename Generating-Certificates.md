So, here I'll try to concentrate all my knowledge about generating certificates for a correct Pass generation.

> Please note that step-by-step instructions might become inexact. If so, open a thread in issues and I'll try to fix it.

## Prerequisites

To achieve our goal, we'll need to install OpenSSL in our CLI. We'll be using it partially or entirely, based on the flow you'll choose below. Install it before going on.

> Please note that using OpenSSL under Windows, might require you additional configuration steps for certain actions.

**Optional**: create a folder `cert` to contain all the data we are going to generate / download.

### Completely understanding the goal

To generate successfully a Pass, we'll need to obtain three elements:

- WWDR (Apple WorldWide Developer Relations) Certificate ([visit Apple PKI Portal to download it](https://www.apple.com/certificateauthority/))
- Signer Certificate (Developer)
- Signer Certificate Key (Developer)

## Ready? Set? Steps!

1) Create a new pass type identifier ([direct link](https://developer.apple.com/account/resources/identifiers/passTypeId/add/)) and provide it with a description and a reverse-domain identifier (starting with "pass."). You will have to put this identifier as a value for `passTypeIdentifier` in the `pass.json` file or as a prop.

2) Confirm and register the new identifier.

3) [In the list of your passTypeIds](https://developer.apple.com/account/resources/identifiers/list/passTypeId) (filter), click on your new pass id to edit it.

4) Click on "Create Certificate". **From now, the instructions will split and you'll have to follow your way between the two below**

---

### Generate certificates through MacOS

---

5) You can now follow the instructions, like providing the Certificate Signing Request required. To generate a Certificate Signing Request (CSR) through `Keychain Access.app`, you can follow [this guide created by Apple](https://help.apple.com/developer-account/#/devbfa00fef7) about the topic.
Once done, you'll be able to download a certificate like `pass.cer`.

6) Once downloaded the certificate in `.cer` format, open the downloaded certificate in macOS Keychain Access. Go in "Certificates" on the left and identify your imported certificate. Right-click on it and select `Export "\<certname\>"`. Choose a password (and write it down) and you will get a PKCS#12 file (`.p12`).

7) Open terminal, place yourself where you want to save the files, and use the following OpenSSL commands, by changing the contents between angular brackets first. You'll have to choose a secret passphrase (and write it down) that you'll use also in the application. First row assumes you didn't create the folder yet.

    ```sh
    # Creating and changing dir
    $ mkdir "certs" && cd $_

    # Extracting key and cert from pkcs12
    # <your-password> for -passin is the pass for the P12
    $ openssl pkcs12 -in <cert-name>.p12 -clcerts -nokeys -out signerCert.pem -passin pass:<your-password>

    # <your-password> for -passin is the pass for the P12. <secret-passphrase> is the pass you'll pass to passkit-generator to decrypt privateKey.
    $ openssl pkcs12 -in <cert-name>.p12 -nocerts -out signerKey.pem -passin pass:<your-password> -passout pass:<secret-passphrase>
    ```

8) Take the WWDR Certificate you downloaded earlier and repeat step 6. Instead of exporting it as `.p12` (you should also be unable to export it as such), export it as `.pem` and save it somewhere great (like... Over The Rainbow? 🌈)

---

### Generate certificates through Terminal

---

5) To provide Apple with the required Certificate Signing Request, we'll have first to generate a private key. Save this private key for future usages.

	```sh
        # If you want to set it a passphrase, add "-passout pass:<your-passphrase>" before "2048".
        # If you follow the passphrase way, you'll probably have to set a "-passin pass:<your-passphrase>"
        # in the next commands and, once done, set it to passkit-generator at key `signerKeyPassphrase`.

        $ openssl genrsa -out <your-key-name>.key 2048
	```

6) Generate a CSR using your private key. Usually, the final file should have a `.csr` extension, but there is no difference: `.csr` is a ASN.1 Base64 encoded text. Therefore it can have any extension you want. You'll be prompted to insert a few information one per prompt. Continue reading.

	> **Please note that to generate a Certificate Signing Request under OpenSSL for Windows, you'll need a configuration file or you'll fall into error.**
	>
	> You can load it by adding to the command above the flag `-config <path/to/.cnf>`
	>
	> Other functions might need a configuration file.

	```sh
	$ openssl req -new -key <your-key-name>.key -out request.certSigningRequest
	```

	In the required information, you'll have to insert Apple CA's information, like below (those among \*\*asterisks\*\*). If none, press Enter to skip. After the email address, you won't need any further information. So press Enter until you won't finish.

	    Country Name (2 letter code) [AU]: **US**
	    State or Province Name [Some-State]: **United States**
	    Locality Name []:
	    Organization Name [Internet Widgits Pty Ltd]: **Apple Inc.**
	    Organizational Unit Name []: **Apple Worldwide Developer Relations**
	    Common Name []: **Apple Worldwide Developer Relations Certification Authority**
	    Email Address []: **your-email**

	> If you are curious about how a CSR is composed, use this command:
	>```sh
	># Optional, just for curious people, like George, even if it's a monkey.
	>$ openssl asn1parse -i -in request.certSigningRequest
	>```

7) Take the generated file `request.certSigningRequest` and upload it to the provisioning portal at step 4. Once processed, you'll be able to download a certificate like `pass.cer`

8) Once downloaded the certificate, you'll have to convert it to `.pem` (from a DER encoded to PEM Base64 encoded). Save the result somewhere safe. You'll be using it in your application.

	```sh
	# .cer to .pem
	$ openssl x509 -inform DER -outform PEM -in <cert name>.cer -out signerCert.pem
	```

9) Convert the private key you generated at the beginning from `.key` to a `.pem` base64 and save it somewhere safe. You'll be using it in your application.

	```sh
	# .key to .pem
	$ openssl rsa -in <your-key-name>.key -outform PEM -out signerKey.pem
	```

10) Take the WWDR Certificate you downloaded earlier and repeat step 9. Export it as `.pem` and save it somewhere awesome (like... Over The Rainbow? 🌈)

---

And you are done. 🎉 Now get back and try to create your first pass!