All engineers can use the shared Vaults within the `cloud-engineering-shared` compartment.  This vault. This prevents everyone from needing to maintain their own vault.  All services requiring vault access should be enabled and working with keys from the vault.

**Each supported region has a vault with the region code in the name**

## Using the Vault
Simply navigate to Vaults and change compartment to `cloud-engineering-shared`.  Depending on region, select the vault to use.  Create Keys and secrets here, or create secrets in YOUR compartment.  Within any resource requiring a vault, you have access to these keys. Simply select the correct compartment and secret when requiring a key.  For example, when standing up a resource stack, you might need to change the compartment to find your key. 

### Master Encryption Keys
It is recommended to use the existing Master key (named like `MASTER-ENCRYPTION-KEY-AES256-PHX`) or create a Master Key (MEK) with your initials at the front, ie `AG-MEK`, so it is easy to find when creating secrets.  

### Secrets
Secrets can be created for various database and middleware products.  Follow the same strategy as above, prepending your initials.  The secret should reflect what it is.  Example: `AG-WLS-PWD` or `AG-DATABASE-SYS`.

It is supported to change the compartment to your own compartment and create the secrets there, leaving the vault and master key in the shared compartment.

