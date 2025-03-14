# Setting up a local development environment

Marmalade is supposed to be run as a flatpak.  
To build the project, the simplest is to use `GNOME Builder`.

1. Generate the openapi jellyfin client from the openapi spec

```sh
pipx install openapi-python-client --include-deps
openapi-python-client \
    generate \
    --overwrite \
    --path "data/jellyfin-openapi.json" \
    --output-path "src/jellyfin_openapi_client"
```

2. In gnome builder, build and run the project## Setting up a local development environment

Marmalade is supposed to be run as a flatpak.  
To build the project, the simplest is to use `GNOME Builder`.

1. Generate the openapi jellyfin client from the openapi spec

```sh
pipx install openapi-python-client --include-deps
openapi-python-client \
    generate \
    --overwrite \
    --path "data/jellyfin-openapi.json" \
    --output-path "src/jellyfin_openapi_client"
```

2. In gnome builder, build and run the project