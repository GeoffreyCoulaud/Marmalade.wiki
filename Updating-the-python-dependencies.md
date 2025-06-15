1. Update `requirements.txt` with the runtime dependencies 
2. Update `requirements.dev.txt` with the dev dependencies
3. Create a virtual environment, and install the dependencies

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.dev.txt
```

4. Install `flatpak-pip-generator`
Note: assumes `~/.local/bin` is in your `$PATH`

```sh
wget https://raw.githubusercontent.com/flatpak/flatpak-builder-tools/refs/heads/master/pip/flatpak-pip-generator
chmod u+x flatpak-pip-generator
mv flatpak-pip-generator ~/.local/bin
```

5. Update the flatpak manifest with the new python dependencies  
Note that the sdk version is taken from the main manifest, so update that if necessary 

```sh
flatpak-pip-generator \
  --runtime=$(jq -r --arg arch "$(uname -m)" '"runtime/\(.sdk)/\($arch)/\(.["runtime-version"])"' com.github.geoffreycoulaud.Marmalade.json) \
  --requirements-file=requirements.txt \
  --output=python3-requirements.json
```