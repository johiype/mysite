---
author: Johith Iype
pubDatetime: 2026-06-13T04:58:53Z
modDatetime: 2026-06-13T00:00:00.000Z
title: Inject Secrets in Ansible Playbook from Bitwarden Secrets Manager
slug: inject-secrets-ansible-playbook-from-bitwarden-secrets-manager
featured: true
draft: false 
hideEditPost: true
tags:
  - Ansible
description: How to inject secrets into your Ansible Playbook from Bitwarden's Secrets Manager using it's Ansible Plugin.
---

This is a short post on how you can host your secrets in Bitwarden Secrets Manager and inject them into your Ansible Playbook during deployment.

## Store your secrets in Bitwarden

Bitwarden’s personal free account offers their Secrets Manager tooling with few limits like 3 projects and 2 machine accounts. 

Adding secrets is really easy. Head over to your secrets manager dashboard, use the Add button on top right corner to create a new Project and a new Secret entry.

![Project Screenshot](@/assets/images/bw_add_button.png)

Adding a new Secret should give you a form box like below. Enter your secret value, select a project and hit Save. 

![Project Screenshot](@/assets/images/bw-secret-id.png)

## Install Bitwarden Plugin for Ansible

Bitwarden Secrets Manager Collection plugin (bitwarden.secrets) for Ansible relies on Bitwarden SDK.

Bitwarden SDK `bitwarden-sdk` is only available to install as a Python package through it’s package manager `pip`. You can install and add `bitwarden-sdk` to your system at global level which is usually disruptive. 

The recommended approach is to create a python virtual environment and install the package inside it - so it remains isolated from your host and won’t interfere with the default system-level python libraries installed at global level. 

However, if you have installed ansible at system level (usually using your host’s package manager), then the ansible binary won’t be able to tap into the bitwarden-sdk library that’s installed inside a python virtual environment. 

The choice is yours at this point, whether to install both Ansilbe and `bitwarden-sdk` pacakge at the system-level, but I choose to install them within an isolated python virtual environment and still call from anywhere without having to manually enter the virtual environment each time. 

`pipx` is the exact tool for this job. You can use it to install Python commands and applications - each residing in their own isolated environments with it's own dependencies and packages and also have them available from the CLI through `$PATH`. Furthermore, the `pipx inject` command can be used to add the `bitwarden-sdk` package to the ansible environment. 

Note that pipx installs ansible under your user’s home directory and adds it to `$PATH` so you can run it from the CLI.

> [!NOTE]
> If you have already installed ansible using a package manager, I’d recommend purging and removing all dependencies of ansible before proceeding.

## Let's install the tools

**Install pipx**

Your host's repositories should carry pipx binaries. For debian: ` sudo apt update && sudo apt install pipx`

Run the below to ensure the required pipx directories are added to your `$PATH` variable

`pipx ensurepath`


**Install Ansible**

`pipx install --include-deps ansible`

`pipx ensurepath`

You may have to refresh your shell environment to update your `$PATH` :
`source ~/.bashrc`

Then run `ansible --version` to ensure successful installation

**Inject bitwarden-sdk library into the ansible binary**

`pipx inject ansible bitwarden-sdk`

**Install Bitwarden secrets manager plugin to your Ansible collections (it depends on the bitwarden-sdk package)** 

`ansible-galaxy collection install bitwarden.secrets`

Verify if `bitwarden.secrets` plugin is availabe for use: `ansible-galaxy collection list | grep -i bitwarden.secrets`

## Let’s fetch the secrets

1. Generate a *machine access token* for your workstation:
    

![bw-new-secret](@/assets/images/bw-new-secret.png)
    
2. Save that *Machine Access Token* to an environment variable in your active ansible deployment shell like below:
    
    `export BWS_ACCESS_TOKEN=<MACHINE_ACCESS_TOKEN_VALUE>`
    
3. Head back to the Secrets tab and copy the *Secret ID* values of your secrets
   
![bw-mahcine-token](@/assets/images/bw-mahine-tken.png)

4. Supply the *Secret ID*s copied from above into the `bitwarden.secrets.lookup` plugin as seen below. The lookup plugin will pull the secrets and feed them into your playbook variables.
    
    Below is a snippet from my playbook of how I supplied the credentials for my NextCloud’s MySQL database:
    
    ```python
    - name: Install NextCloud on appserver02
    hosts: appserver02
    vars:
    	mysql_user: "{{ lookup('bitwarden.secrets.lookup', '<Secret ID>') }}" 
    	mysql_password: "{{ lookup('bitwarden.secrets.lookup', '<Secret ID>') }}"
    ```
    
5. Save and run your Ansible playbook a usual.

