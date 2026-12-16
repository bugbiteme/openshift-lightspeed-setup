# openshift-lightspeed-setup

Resources and instructions for setting up OpenShift Lightspeed (OLS) on OpenShift Container Platform (OCP).

1. Install the `OpenShift Lightspeed Operator` from the `Ecosystem->Software Catalog`

  - The default namespace is `openshift-lightspeed`. It will be created if it does not already exist.

2. Create an `OLSConfig` custom resource.

  - Before proceeding, create a secret for your LLM API key in the namespace where you will deploy OLS.

  ```bash
  oc create secret generic rhoai-api-keys --from-literal=apitoken=sk-XXXXXX -n openshift-lightspeed
  ```

  - You can create the resource through the form in the Operator UI, or you can update and apply the `OLSConfig` manifest:

  ```bash
  oc -n openshift-lightspeed apply -f k8s/olsconfig.yaml
  ```
