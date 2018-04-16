Slate uses a local express server and serve most of your assets from `https://localhost:8080`. It's a good idea to create a trusted SSL certificate on your device so localhost assets served via `https` are never blocked.

> ⓘ The below steps probably only work in MacOS.

1. Copy and paste the command below into your terminal to navigate to your home directory, create a folder called `.localhost_ssl`, and then navigate to that folder:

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

3. Open the current folder by entering `open .` in your terminal, and then double-click on the `server.crt` file.

4. The Keychain Access app should open. Click `Add Certificate`.

5. In the side navigation column of the Keychain Access app, click the **Certificates** category and then double click the `localhost` certificate from the list of certificates.

6. A window will open. Inside the window, click the `> Trust` accordian toggle.

7. Change the `Secure Socket Layer (SSL)` setting to `Always Trust`.

8. Click the `x` in the top left corner of the window. You will be be prompted if you wish to save your changes. Save your changes.

9. Your device should now always trust `https://localhost`