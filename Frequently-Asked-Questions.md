# Does NGIAB have X model?

The summary of NGIAB models with links to upstream code and version information is listed at https://github.com/CIROH-UA/NGIAB-CloudInfra/blob/main/docs/03_04_MODELS.md.

Currently (07/09/2026), the NGIAB builds of dHBV2.0 (MTS and daily) and CASAM are broken. We are aware of these issues and working on fixes.

# I can't run Docker, can I still run NGIAB?

Yes! We have recently added support for usage with Podman. Once Podman is installed and you have started a machine, you can run the guide script with `./guide.sh -p`.

# Can I run t-route independently?

You can indeed run routing separately. This can be done inside the Docker image with a command that looks like: `docker run --rm -it -v "/absolute/path/to/local/ngen/dir:/ngen/ngen/data" --entrypoint /bin/bash awiciroh/ciroh-ngen-image:latest -c "cd /ngen/ngen/data && python3 -m nwm_routing -f -V4 /ngen/ngen/data/config/troute.yaml"`

Or, you can install t-route locally and run the Python command locally. Build instructions are https://github.com/CIROH-UA/t-route in the README.

# I found a bug. How do I report this to the dev team?

Please open an issue!