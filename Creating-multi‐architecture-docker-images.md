Since we need to build the docker images for specific architectures, we need to build them into a machine with the defined architecture.

Then, to combine more architectures under the same tag on Docker Hub, we can follow this step-by-step guide:

1. Build the image on different architectures appending a tag called "x.x.x-<architecture>", where "x.x.x" is the version.
2. Push the image with the tag to Docker Hub for all the available architectures.
3. Create a manifest for the different architectures, unifying them under two tags: "x.x.x" and "latest".

```
docker manifest create hotay/enygmah:x.x.x \
--amend hotay/enygmah:x.x.x-arm64 \
--amend hotay/enygmah:x.x.x-amd64
```

Then:

```
docker manifest push hotay/enygmah:x.x.x
```

And for the "latest" tag

```
docker manifest create hotay/enygmah:latest \
--amend hotay/enygmah:x.x.x-arm64 \
--amend hotay/enygmah:x.x.x-amd64
```

Then:

```
docker manifest push hotay/enygmah:latest
```

4. Remove the old temporary tags, called `x.x.x-<architecture>`.

Note: We are currently only building versions for linux-arm64 and linux-amd64. The linux-arm64 version will work perfectly on macOS devices with an Apple Silicon chip, and the linux-amd64 version will work perfectly on Windows with WSL and on macOS devices with an Intel chip.