Welcome to the accessibility-checker wiki!


# Uv as pip replacement
[link I learned from](https://blog.appsignal.com/2025/09/24/switching-from-pip-to-uv-in-python-a-comprehensive-guide.html#replacing-pip-with-uv-for-dependency-management)
I had too many issues with pip and virtual environments, so now I have made a uv version of our packages. This will help with these pain points:

- All being on the same version of a lib
- Automatically add packages used to a file for syncing
- Faster
- Works with pip
- Better handling of virtual environments

If you don't want to use it, you don't have to

## Installation

### Linux and mac
```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Windows Powershell
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```


## Commands to know:
### Add packages
uv add [package]
uv add --dev [package] #only installed in a dev environment. Useful for pytest and py-spy

### Run
uv run filename.py
uv run tool  

### Remove
uv remove package

### Sync and update
uv sync

### Sync from pip
uv pip install -r requirements.txt




