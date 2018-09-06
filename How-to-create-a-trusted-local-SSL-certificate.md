> ⓘ As of Slate v1.0.0-beta.7, we are now defaulting to referencing assets using your local IP address on port 3001 (`xxx.xxx.xxx.xxx:3001`). We're still working out the kinks, one of which is how to create a SSL cert. This guide is still applicable for `beta.6` versions and below.

> ⓘ The steps below only work in macOS.

Slate uses a local Express server that serves most of your assets from `https://localhost:8080`. It's a good idea to create a trusted SSL certificate on your device so the assets, served via `https`, are never blocked.



1. Copy and paste the command below into your terminal to navigate to your home directory, create a folder called `.localhost_ssl`, and navigate to that folder:

```
cd && mkdir .localhost_ssl && cd .localhost_ssl
```

2. Copy and paste the command below to generate a new SSL certificate and key:

```
openssl req \
    -newkey rsa:2048 \
    -x509 \
    -nodes \
    -keyout server.key \
    -new \
    -out server.crt \
    -subj /CN=localhost \
    -reqexts SAN \
    -extensions SAN \
    -config <(cat /System/Library/OpenSSL/openssl.cnf \
        <(printf '[SAN]\nsubjectAltName=DNS:localhost')) \
    -sha256 \
    -days 3650
```

3. Open the current folder by entering `open .` in your terminal, and double-click on the `server.crt` file.

4. The Keychain Access app will open. Click `Add Certificate`.

5. In the side navigation column of the Keychain Access app, in the `Category` panel, click `Certificates` and double click the `localhost` certificate from the list of certificates that was just created.

6. Once the window has opened, open the `Trust` accordion panel.

7. Update the `Secure Sockets Layer (SSL)` value to `Always Trust`.

8. Close the window and you will be prompted to input your password to save your changes.

9. Your device is now all set up to trust `https://localhost`!