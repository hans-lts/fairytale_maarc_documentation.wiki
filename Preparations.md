You'll need to complete several preparations before you can reach the API service. In this guide, we'll look at what those requirements are.

#### Application environments

Because you will be required to test your application against the state's [staging environment](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Environments#staging) before full implementation, plan in advance how you will handle hosting.

**Common implementations:**
 - Two servers: one hosting the production instance, one hosting the staging instance
 - One server: separate staging and production instances
 - One server: one instance that can switch between staging and production calls

#### Server addresses

You will need to provide the static IP address(s) of server where your application will be hosted. DHS will want to know which IP address is for Staging and which is for Production.

If you are using a single-server solution, let DHS know the IP is the same for both.

DHS will add these IPs to their firewall **(this process may take up to two weeks)**.

#### SSL certificates

DHS uses a certificate-based mutual authentication meaning, they will give you a certificate to install on your outbound server (you may need to speak with your networking team for this step).

Additionally, you will need to generate two certificates - one for Staging and one for Production.
The staging certificate may be self signed but the production certificate should come signed from your certificate provider.

DHS will have you make a request to their service and will extract the key at that point.

**Important:** your application will need direct access to the certificate you generate (or your provider generated). Ensure you are given a copy of the .crt and .key files or a .pfx keystore.

#### API key

The last step in preparing to connect to the MAARC report service is to generate an API key for your agency. You will, again, need a staging and production key. These keys can be generated from the relevant dashboard ([see environment for more](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Environments)). 

**Important:** The keys have a one year expiration and at present, there is no way to automate renewal. Building a mechanism to notify you if a key expiration is approaching is recommended.

**Note:** If you are responsible for multiple agencies, you will need to register new accounts for each ORI. 

1 account -> one ORI -> one API key
