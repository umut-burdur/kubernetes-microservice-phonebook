# Instructions

You will see two files named as k8s and phonebook-chart. k8s folder contains all yaml files to run phonebook app. Ingress file is created for demo purposes, it is not connected to any cloud provider. Credentials are currently commented out to verify baseline functionality. Secret and ConfigMap files have been implemented as the final step of the configuration. Normally, these confidential values should be kept in secret.

In phonebook-chart file you can find helm files. Also, you can find helm repo in https://github.com/umut-burdur/phonebook-helm-repo. 

Helm command:
```bash
helm repo add phonebook-repo https://raw.githubusercontent.com/umut-burdur/phonebook-helm-repo/refs/heads/main
```