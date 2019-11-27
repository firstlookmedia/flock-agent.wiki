## Install Flock Agent on macOS

The simplest way to install Flock Agent, and to ensure you get automatic updates, is to use Homebrew. First [install Homebrew](https://brew.sh/) if you don't already have it. Then open the Terminal app and run:

```sh
# Add the First Look Media tap
brew tap firstlookmedia/homebrew-firstlookmedia

# Install Flock Agent
brew cask install flock-agent
```

If you prefer to install Flock Agent without Homebrew, download and install the latest version from the [GitHub releases](https://github.com/firstlookmedia/flock-agent/releases).

Then launch Flock from `/Applications`.

## Install Flock Agent in Linux

### Debian or Ubuntu

Make sure you have `apt-transport-https` installed, and add the FLM code repository key:

```
sudo apt update
sudo apt install -y curl gnupg apt-transport-https
curl -L https://packagecloud.io/firstlookmedia/code/gpgkey | sudo apt-key add -
```

Add the repository, depending on your operating system:

- Ubuntu 18.04 (bionic)
  ```
  echo "deb https://packagecloud.io/firstlookmedia/code/ubuntu/ bionic main" | sudo tee -a /etc/apt/sources.list.d/firstlookmedia_code.list
  ```
- Ubuntu 19.04 (disco)
  ```
  echo "deb https://packagecloud.io/firstlookmedia/code/ubuntu/ disco main" | sudo tee -a /etc/apt/sources.list.d/firstlookmedia_code.list
  ```
- Ubuntu 19.10 (eoan)
  ```
  echo "deb https://packagecloud.io/firstlookmedia/code/ubuntu/ eoan main" | sudo tee -a /etc/apt/sources.list.d/firstlookmedia_code.list
  ```
- Debian 10 (buster)
  ```
  echo "deb https://packagecloud.io/firstlookmedia/code/debian/ buster main" | sudo tee -a /etc/apt/sources.list.d/firstlookmedia_code.list
  ```
- Debian 11 (bullseye)
  ```
  echo "deb https://packagecloud.io/firstlookmedia/code/debian/ bullseye main" | sudo tee -a /etc/apt/sources.list.d/firstlookmedia_code.list
  ```

Install Flock Agent:

```
sudo apt update
sudo apt install -y flock-agent
```

### Fedora

We only have repositories for Fedora 30. Install using this script:

```
curl -s https://packagecloud.io/install/repositories/firstlookmedia/code/script.rpm.sh | sudo bash
```

Or check the [manual instructions](https://packagecloud.io/firstlookmedia/code/install#manual-rpm).

### Build from source

If you'd like to build from source, follow the [build instructions](https://github.com/firstlookmedia/flock-agent/blob/master/BUILD.md).
