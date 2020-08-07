### Release new xud-docker version

1. Update setup.sh utils version. Create a release PR branch named `chore/release-xx-xx-xx`. The commit message should be "chore: release version xx.xx.xx"
2. Merge the release PR
3. Create a Git tag `YY.MM.dd` with release notes on GitHub
4. Build utils from Discord #xud-docker-bot channel with command `.build utils`
5. Create and push manifest list
```
docker manifest create exchangeunion/utils:xx.xx.xx --amend exchangeunion/utils:latest__x86_64 --amend exchangeunion/utils:latest__aarch64
docker manifest push exchangeunion/utils:xx.xx.xx
```
N.B. Docker manifest is an experimental feature. Use `export DOCKER_CLI_EXPERIMENTAL=enabled` to enabled it temporarily.

### Update image version

1. Update image/name/src.py
2. Update version in image/utils config/template.py

