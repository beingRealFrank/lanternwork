# Tilt live_update explained: sync, run, restart_container, fall_back_on

Source of truth: the Tilt docs on [Live Update](https://docs.tilt.dev/live_update_tutorial.html) and the [Tiltfile API](https://docs.tilt.dev/api.html). Image and path names are examples. See also [Tiltfile recipes](tilt-recipes) and [Tiltfile API reference](tiltfile-api).

`live_update` lets Tilt push changed files straight into a running container instead of rebuilding the image and redeploying. It is an argument to `docker_build` (or `custom_build`) and takes a list of steps that run in order.

```python
docker_build(
    'myorg/web', '.',
    live_update=[
        fall_back_on(['package.json', 'package-lock.json']),
        sync('./src', '/app/src'),
        run('npm run build', trigger=['./src']),
    ],
)
```

## The steps

- **`sync(local_path, remote_path)`** copies changed files from your machine to the container. Local paths are relative to the Tiltfile.
- **`run(cmd, trigger=[...])`** runs a command inside the container after files are synced. With `trigger`, it runs only when a changed file matches one of the paths; without it, it runs on every sync.
- **`fall_back_on(files)`** names files whose change should skip live update and do a full image rebuild, for example dependency manifests. List it first.
- **`restart_container()`** restarts the container's main process after the other steps. It is placed last. It only works with images built by Tilt that support it; check the docs for your setup.

## Rules that save debugging time

- Every file you `sync` must also be part of the image's build context, or Tilt will report an error.
- If a change touches a file that matches `fall_back_on`, Tilt rebuilds the image; that is how you stay correct when dependencies change.
- Use `ignore=` or `only=` on `docker_build` so unrelated edits don't trigger anything at all.
- If the container doesn't change after a save, open the resource's log in the Tilt UI: live update steps are printed there.
- Compiled languages usually need a `run` step that rebuilds inside the container, or a full rebuild.

---

Editing Tiltfiles in a JetBrains IDE? [Loopfile](https://plugins.jetbrains.com/plugin/36122-loopfile) adds highlighting for these built-ins, completion with short documentation, and Cmd+click on `load()` and `include()` paths.
