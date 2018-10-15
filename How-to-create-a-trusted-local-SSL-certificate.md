# How to create a trusted local SSL certificate

> ⓘ The steps below only work in macOS.

Slate uses a local Express server to serve your assets locally. It's a good idea to create a trusted, self-signed SSL certificate on your device so the assets, served via `https`, are never blocked.

<table class="image">
<caption align="bottom"><em>An example of https requests to your local asset server being blocked</em></caption>
<tr><td><img src="https://user-images.githubusercontent.com/4837696/46975905-d8c08400-d095-11e8-933e-d07af7212a49.png" alt="An example of https requests to your local asset server being blocked"/></td></tr>
</table>

<table class="image">
<caption align="bottom"><em>An example of https requests to your local asset server being blocked</em></caption>
<tr><td><img src="https://user-images.githubusercontent.com/4837696/46975769-81221880-d095-11e8-992d-ff0f0fe08bb9.png" alt="An example of Chrome warning you of an untrusted https certificate"/></td></tr>
</table>

1. Run the following commands to install [mkcert](https://github.com/FiloSottile/mkcert). See the [installation docs](https://github.com/FiloSottile/mkcert#installation) for more details.

```
brew install mkcert
```

2. Copy and paste the bash function into your terminal or into your `.bashrc` file:

```bash
function ssl-check() {
    f=~/.localhost_ssl;
    ssl_crt=$f/server.crt
    ssl_key=$f/server.key
    b=$(tput bold)
    c=$(tput sgr0)
    
    local_ip=$(ipconfig getifaddr $(route get default | grep interface | awk '{print $2}'))
    # local_ip=999.999.999 # (uncomment for testing)
    
    domains=(
        "localhost"
        "$local_ip"
    )
    
    if [[ ! -f $ssl_crt ]]; then
        echo -e "\n🛑  ${b}Couldn't find a Slate SSL certificate:${c}"
        make_key=true
    elif [[ ! $(openssl x509 -noout -text -in $ssl_crt | grep $local_ip) ]]; then
        echo -e "\n🛑  ${b}Your IP Address has changed:${c}"
        make_key=true
    else
        echo -e "\n✅  ${b}Your IP address is still the same.${c}"
    fi
    
    if [[ $make_key == true ]]; then
        echo -e "Generating a new Slate SSL certificate...\n"
        count=$(( ${#domains[@]} - 1))
        mkcert ${domains[@]}
    
        # Create Slate's default certificate directory, if it doesn't exist
        test ! -d $f && mkdir $f
    
        # It appears mkcert bases its filenames off the number of domains passed after the first one.
        # This script predicts that filename, so it can copy it to Slate's default location.
        if [[ $count = 0 ]]; then
            mv ./localhost.pem $ssl_crt
            mv ./localhost-key.pem $ssl_key
        else
            mv ./localhost+$count.pem $ssl_crt
            mv ./localhost+$count-key.pem $ssl_key
        fi
    fi
}
```
3. Run the function you just declared in step 2:
```bash
ssl-check
```

4. Start Slate:
```bash
yarn start
```

5. You should now get a security lock at the top of your window with no full-screen screen warnings and no ERR_CERT_COMMON_NAME_INVALID errors:

<table class="image">
<caption align="bottom"><em>An example of https requests to your local asset server being blocked</em></caption>
<tr><td><img src="https://user-images.githubusercontent.com/4837696/46976079-6603d880-d096-11e8-96ae-78e02daf6852.png" alt="No warnings or errors! All good start developing."/></td></tr>
</table>