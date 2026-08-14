# netbox-docker

This repo is to build custom Netbox container with plugins.

## Plugins

- [netbox-reorder-rack](https://github.com/netbox-community/netbox-reorder-rack)
- [netbox-topology-views](https://github.com/netbox-community/netbox-topology-views)

## Usage

_Updating netbox_

To update the version of Netbox we want to build for, update the `.envrc` to increment the `NETBOX_VERSION`

_Updating plugin_

In the `plugin_requirements.txt` increment the version of the plugin you want to build

_Adding new Plugins_

You need to add you pip package in the `plugin_requirements.txt` and update `configuration/plugins.py`

_Building localy_

```
docker login -u USERNAME --password github_personal_access_token ghcr.io
source .envrc
docker build --pull --build-arg NETBOX_VERSION="$NETBOX_VERSION" -t "netbox:v$NETBOX_VERSION-custom-plugins" .
# Test plugins worked
docker run --rm -e SECRET_KEY="SECRET_KEY" "netbox:v$NETBOX_VERSION-custom-plugins" python /opt/netbox/netbox/manage.py check
docker push ghcr.io/OWNER/IMAGE_NAME:TAG
```

then when you want to use the image in your docker compose or Ansible.

```
service:
  netbox:
    image: ghcr.io/OWNER/IMAGE_NAME:TAG
...
```
