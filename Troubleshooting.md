If you're having trouble installing NGIAB, maybe some of these tips will help! If your issue was not resolved after reading through this guide, please open an issue in this repository.

# General troubleshooting

## Segmentation fault during Docker build

Make sure you have enough storage on your device. For Windows machines, make sure you have space on your `C:` drive. We recommend at least 8GB of storage.

## I got `cd: no such file or directory`

When copying and pasting a command, make sure you replace the default paths like `/path/to/directory` with the actual path on your machine.

## I got a `cannot remove file, permission denied` error

If you are using Windows, please make sure you are running NGIAB in WSL.

# WSL-specific

## Git not installed in WSL

Make sure you are using the Ubuntu WSL distribution. To swap over to WSL, please run the following command.

```
wsl --install -d Ubuntu
```

## Docker not installed in WSL

If you installed Docker before WSL, you will likely need to install a new WSL distribution and set it as your default.

```
wsl --install -d Ubuntu
```

## Having trouble setting up a password

The Ubuntu command line remains blank with no blinking cursor, even when you are typing. This is normal and by design for your privacy.
