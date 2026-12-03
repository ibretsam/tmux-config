# tmux configuration backup

Snapshot from 2026-12-03, captured with tmux 3.6a.

- `.tmux.conf`: an unchanged copy of the active `~/.tmux.conf`.
- `plugins.lock.json`: repository URLs and installed commits for all eight plugins.
- `plugin-config/tmux-which-key/`: the installed which-key configuration and generated initialization file.

The main prefix is **Ctrl-s**, with **Ctrl-a** as a second prefix. The theme is Catppuccin Mocha. The plugin checkouts and saved tmux sessions are excluded from this repository.

## Restore

Install `tmux`, `git`, Python 3, `yq` version 4 or newer, `fzf` (including `fzf-tmux`), and `bat`. Configure your terminal to use a Nerd Font for the icons. `zoxide` is optional for sessionx integration.

Clone this private repository using an authenticated GitHub client:

```sh
gh repo clone ibretsam/tmux-config ~/tmux-config
cd ~/tmux-config
```

The following restores the recorded plugin versions and configuration. It checks for existing destination files and plugin directories before making changes; move any existing installation aside before restoring. Run it from the cloned repository:

```sh
python3 - <<'PY'
import json
import shutil
import subprocess
from pathlib import Path

backup = Path.cwd()
target = Path.home()
plugin_root = target / '.tmux/plugins'
plugins = json.loads((backup / 'plugins.lock.json').read_text())['plugins']
destinations = [target / '.tmux.conf'] + [plugin_root / p['directory'] for p in plugins]
existing = [str(p) for p in destinations if p.exists() or p.is_symlink()]
if existing:
    raise SystemExit('Move existing paths aside before restoring:\n' + '\n'.join(existing))

plugin_root.mkdir(parents=True, exist_ok=True)
for plugin in plugins:
    directory = plugin_root / plugin['directory']
    subprocess.run(['git', 'clone', '--no-checkout', plugin['repository'], str(directory)], check=True)
    subprocess.run(['git', '-C', str(directory), 'checkout', '--detach', plugin['commit']], check=True)
    subprocess.run(['git', '-C', str(directory), 'submodule', 'update', '--init', '--recursive'], check=True)

for relative in ['config.yaml', 'plugin/init.tmux']:
    shutil.copy2(backup / 'plugin-config/tmux-which-key' / relative,
                 plugin_root / 'tmux-which-key' / relative)
shutil.copy2(backup / '.tmux.conf', target / '.tmux.conf')
print('Configuration restored. Start tmux to load it.')
PY
```

Start `tmux`, or reload the configuration in an existing session with **Ctrl-s**, then **r**.

## Refresh the backup

The backup is a snapshot, not a symlink to the active configuration. On the original machine, refresh it with:

```sh
cd ~/.tmux
cp ~/.tmux.conf .tmux.conf
cp plugins/tmux-which-key/config.yaml plugin-config/tmux-which-key/config.yaml
cp plugins/tmux-which-key/plugin/init.tmux plugin-config/tmux-which-key/plugin/init.tmux
python3 - <<'PY'
import json
import subprocess
from pathlib import Path

path = Path('plugins.lock.json')
manifest = json.loads(path.read_text())
manifest['tmux_version'] = subprocess.check_output(['tmux', '-V'], text=True).strip().removeprefix('tmux ')
for plugin in manifest['plugins']:
    plugin['commit'] = subprocess.check_output(
        ['git', '-C', str(Path('plugins') / plugin['directory']), 'rev-parse', 'HEAD'], text=True
    ).strip()
path.write_text(json.dumps(manifest, indent=2) + '\n')
PY
git add .tmux.conf plugin-config plugins.lock.json
git diff --cached
git commit -m "Update tmux configuration backup"
git push
```

If plugins are added or removed, update the entries in `plugins.lock.json` as well. Local edits to plugin source code need a separate backup; the revision manifest records committed versions only.
