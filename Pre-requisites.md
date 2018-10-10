## Pre-requisites

* A website which will host the components.
* CP must have the Relatives Gateway feature purchased and enabled. PCS will issue the CP with these items: a **short provider name** (e.g. xyz) which can be used to access the PCS-hosted RG website, for example https://www.relativesgateway.co.uk/xyz, and a **provider ID** which is required for RG API authentication
* CP should create a training Service User, and assign to them a relative who should have a valid email address. This email address will be used by the developer to log into RG and verify that the application is working as expected.

## Whitelist
Please note that you must notify PCS of the URL of your 3rd party website from which the RG API requests will be coming. The website will then be added to our whitelist. Without this all API requests will fail.