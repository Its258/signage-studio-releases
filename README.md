# Signage Studio releases

Download the latest public Signage Studio package. It includes the Ubuntu installation guide and updater setup. [Latest release](https://github.com/Its258/signage-studio-releases/releases/latest)

## Enable updates

After installing the generic Ubuntu package, set `/etc/signage-updater/signage-studio.json` to the following and use the companion installer described in the package's `UPDATE.md`.

```json
{"repository":"Its258/signage-studio-releases"}
```

Use **Settings → Updates → Update** to check for the latest regular release and confirm the installation. The public release feed supports downloads without a GitHub token. The updater checks the archive's SHA-256 digest before deployment.
