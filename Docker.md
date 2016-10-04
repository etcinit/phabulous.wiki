# Quick start

You can pull and run the latest version (from `HEAD`) of Phabulous using a pre-built image stored on [Quay.io](https://quay.io). This might be convenient if you are using a container-based platform or don't want to mess with application binaries.

> **WARNING:** Given that this image is built every time new commits are landed on `master`, **we can't guarantee that it will be stable**. Use at your own risk.

To get a working Phabulous server with a single command, you can run (with your own configuration):

```bash
docker run -ti --rm \
  -e SLACK_TOKEN=xoxb-00000000000-aaaaaaaaaaaaaaaaaaaaaaaa \
  -e CONDUIT_API=https://phabricator.replace.me \
  -e CONDUIT_TOKEN=api-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx \
  quay.io/etcinit/phabulous
```

All configuration keys should be customizable using environment variables (as mentioned [here](https://github.com/etcinit/phabulous/wiki/Help-%26-Troubleshooting#environment)). Alternatively, you can also mount a local volume with your `main.yml` to `/go/src/github.com/etcinit/phabulous/config/` inside the container.