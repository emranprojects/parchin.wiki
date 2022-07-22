Parchin currently uses [Let's Encrypt](https://letsencrypt.org/) for establishing a secure SSL connection.  
Let's Encrypt currently issues 3-month certificates as a free plan. So it's necessary to keep the certificates up to date every 3 months (or more frequently) by going through the renewal process.  
## Privilege
The renewal procedure needs access to the DNS panel, which currently is managed by ArvanCloud. Only admins of that panel can update DNS records.
## Renewal Procedure
Here are the steps to renew `myparchin.com` certificates in production:
- Make sure the [certbot](https://certbot.eff.org/) is installed on your local machine.
- Run `sudo certbot certonly --preferred-challenges dns --manual` and keep going on with the interactive procedure.
  - Make sure you enter both `myparchin.com` and `api.myparchin.com` when requested.
- Certbot will ask you to add a specific TEXT record into the [DNS settings](https://npanel.arvancloud.com/cdn/myparchin.com/dns) of `myparchin.com`.
- After adding the record just continue the certbot procedure to finish out. The certbot will generate `fullchain.pem` and `privkey.pem` files alongside some other files.
- Update the [SSL_FULL_CHAIN_FILE](https://github.com/emranprojects/parchin/settings/secrets/actions/SSL_FULL_CHAIN) and [SSL_PRIVATE_KEY_FILE](https://github.com/emranprojects/parchin/settings/secrets/actions/SSL_PRIVATE_KEY) environment variables with the content of new `fullchain.pem` and `privkey.pem` files, respectively.
- Run the [Update SSL certs](https://github.com/emranprojects/parchin/actions/workflows/update-ssl-certs.yml) workflow. It will replace the new certificates at the Parchin server.