```
flatpak-builder --force-clean --user --install --install-deps-from=flathub --sandbox /tmp/ilspy-build/ org.example.ilspy.yml
```

```
flatpak override --user --filesystem=/path/to/app:ro org.example.ilspy
```
