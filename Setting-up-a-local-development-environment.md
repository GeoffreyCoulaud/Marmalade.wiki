Marmalade is supposed to be run as a flatpak.  
To build the project, the simplest is to use `GNOME Builder`.

1. Generate the openapi jellyfin client from the openapi spec

```sh
pipx install openapi-python-client --include-deps
openapi-python-client \
    generate \
    --overwrite \
    --path "data/jellyfin-openapi.json" \
    --output-path "src/tmp"
```

2. Move the generated code up, and clean up the unused boilerplate

```sh
mv src/tmp/jellyfin_api_client src/jellyfin_api_client
rm -rf src/tmp
```

3. In gnome builder, build and run the project