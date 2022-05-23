It is possible to store your private keys on an external service rather than on _.env_. The main advantages are:

1. You do not have to store the private key in the application.
2. You can revoke access to the private key directly from the external service.

Community member @vulogov kindly contributed with tooling to store the private key in two such services: [AWS Secrets Manager](https://docs.aws.amazon.com/crypto/latest/userguide/awscryp-service-sm.html) and [Vault by HashiCorp](https://www.vaultproject.io/).

Feel free to checkout [@vulogov's pull request](https://github.com/coccoinomane/crabada.py/pull/111) if you want to give it a try 🙂
