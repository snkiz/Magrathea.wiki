Magrathea backs up every server each day, but those backups sit in `/opt/minecraft/backups`, which belongs to the `minecraft` user. That means a helper, a mod or a slip on the web page can delete them. And if the disk dies, they die with it.

The fix is a **separate copy**, somewhere the `minecraft` user can't reach. It only protects you once you set it up. Until then, the web page shows a notice.

## The basics

1. **Use another drive.** A second disk, or a share from another machine, mounted on this one.
2. **Make a folder on it as root**, so the `minecraft` user can't change it:

   ```
   sudo mkdir /path/to/the/drive/magrathea-backups
   ```

3. **Point the off-box copy at it:**

   ```
   sudo MCSoffbox set /path/to/the/drive/magrathea-backups
   ```

From then on, every hour, new finished backups are copied there and checked. Nothing in that folder is ever deleted or overwritten.

`MCSoffbox` refuses a folder the `minecraft` user could change. It also refuses a folder on the same disk as the servers, unless you add `--same-disk-ok` for a trial.

## Checking on it

```
sudo MCSoffbox status
```

If the drive is unplugged, copying pauses instead of filling up the main disk, and catches up when the drive is back.

## Clearing old copies

The separate copy never deletes anything, so it keeps growing. Clearing old copies is up to you, as root.

To stop the copying: `sudo MCSoffbox off`
