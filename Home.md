# Getting started ⚡️

* ▶️ [Getting Started (this page)](#pep-getting-started)
* ⏬ [Deploy and Configure the PEP](Deploy-And-Configure-the-PEP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Platform Resource Management](Platform-Resource-Management)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Access Enforcement](Access-Enforcement)
* ⏬ [Swagger API](Policy-Enforcement-Point-API)

# PEP Preparation

## Container

The PEP Service is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own PEP Service](Deploy-And-Configure-the-PEP)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/um-pep-engine/releases) available on Docker Hub as [eoepca/um-pep-engine:latest](https://hub.docker.com/r/eoepca/um-pep-engine)

In this guide, we assume using a locally packaged Policy Enforcement Point (PEP) so we will refer to `um-pep-engine:latest` as the docker image. Please substitute with your image tag.

## Pre-Requirements

The PEP can serve as a self-standing capabilities catalogue but, in order to intercept and enforce policy-based access control based on UMA the following endpoints need to be configured:

* OIDC and UMA Endpoints (exposed by a Login Service), enabling ticket generation and Policy Enforcement

If you do not have these endpoints available, please follow the Login Service wiki to setup a dedicated instance.

## Description

The PEP service is a component that runs ad-hoc to each Platform Resource Server and enforces policy-based access control, allowing Resource Owners, and Resource Servers to register and manage their Platform resources (endpoints, operations, offerings...).



> ⏭️ Next step: [Deploy and Configure the PEP](Deploy-And-Configure-the-PEP)
