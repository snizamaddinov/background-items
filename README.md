# background-items

A command that lists, disables and removes the items macOS shows in System Settings under "Allow in the Background", including the ones left behind by deleted apps.

## Install

```sh
brew install snizamaddinov/tap/background-items
```

## Use

```sh
background-items list                        # everything that can run in the background
background-items list --missing              # items whose app is gone

sudo background-items disable google         # stop matching items and keep them off
sudo background-items enable google          # undo disable or lock
sudo background-items remove google          # stop them and remove their launchd files
sudo background-items remove --lock google   # also stop the app from recreating them
sudo background-items remove --missing       # clean up after deleted apps
sudo background-items reset                  # reset the whole list, then reboot
```

Names match any part of an item's name, label or path. Commands that change something show the matching items and ask first; `-y` skips the question.

## Good to know

- Removed files are moved to `/Library/Application Support/background-items/removed`, in a folder for each run. To restore one, move it back to its original path.
- An app on a disconnected drive counts as missing, so connect your drives before using `remove --missing`.
- `reset` can't be undone. Installed apps register their items again.
- Items inside an app bundle can only be disabled. Delete the app to remove them.

## License

[MIT](LICENSE)
