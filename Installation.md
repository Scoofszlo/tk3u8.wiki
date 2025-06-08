This section will walk you through the process of setting up the required environment and installing all necessary dependencies to get tk3u8 running on your system.

> [!IMPORTANT]  
> This guide applies specifically to the latest version only.

## Installation

There are two ways to install tk3u8:

1. **Using Git and uv** (recommended): Clone the repository using Git and use `uv` to run the program. This method helps avoid potential issues and is best for most users.
2. **Using `pip`**: Install it using a command-line: `pip install tk3u8`. Use this only if you are knowledgeable enough and you are comfortable installing the dependencies of this program system-wide. Doing so may conflict with those already installed on your system so please proceed with caution.

### Using Git and uv


#### Requirements
- Windows or Linux
- Python `>=3.10.0`
- ffmpeg
- uv
- Git

#### Steps
1. Install Python 3.10.0 or above. Ensure `Add Python x.x to PATH` is checked.
2. Install [ffmpeg](https://ffmpeg.org/download.html). Ensure ffmpeg is added to [PATH](https://phoenixnap.com/kb/ffmpeg-windows#Step_3_Add_FFmpeg_to_PATH).
3. Install [Git](https://git-scm.com/downloads/win).
4. Install uv, through `pip` command or via [Standalone installer](https://docs.astral.sh/uv/getting-started/installation/#standalone-installer).
    ```sh
    pip install uv
    ```
5. Clone this repository using Git.
    ```sh
    git clone https://github.com/Scoofszlo/tk3u8.git
    ```
6. Change the current directory to the project's folder.
    ```sh
    cd tk3u8
    ```
7. Use the latest published release. (Skip this step if you want to use all of the latest changes and updates from this repository.)
    ```sh
    git checkout tags/v0.3.1
    ```
8. Run the program.
    ```sh
    uv run tk3u8 -h
    ```
    When installed properly, the output should look like this:
    ```text
    Usage: tk3u8 [-h] [-q {original,uhd_60,uhd,hd_60,hd,ld,sd}] [--proxy PROXY]
                 [--wait-until-live] [--timeout TIMEOUT] [--log-level {DEBUG,ERROR}] 
                 [-v] username

    tk3u8 - A TikTok live downloader

    Positional Arguments:
      username              The username to be used for recording live stream

    Options:
      -h, --help            show this help message and exit
      -q {original,uhd_60,uhd,hd_60,hd,ld,sd}
                            Specify the quality of the video to download. Default: original
      --proxy PROXY         The proxy server to use for downloading. Sample format: 127.0.0.1:8080
      --wait-until-live     Let the program wait until the user goes live to start downloading stream
      --timeout TIMEOUT     Set the timeout in seconds before rechecking if the user is live.
      --log-level {DEBUG,ERROR}
                            Set the logging level (default: no logging if not used)
      -v, --version         Show the program's version
    ```

### Using `pip`

#### Requirements
- Windows or Linux
- Python `>=3.10.0`
- ffmpeg

#### Steps
1. Install Python 3.10.0 or above. Ensure `Add Python x.x to PATH` is checked.
2. Install [ffmpeg](https://ffmpeg.org/download.html). Ensure ffmpeg is added to [PATH](https://phoenixnap.com/kb/ffmpeg-windows#Step_3_Add_FFmpeg_to_PATH).
3. Install `tk3u8` using `pip install`.
    ```sh
    pip install tk3u8
    ```
4. Run the program.
    ```sh
    tk3u8 -h
    ```
    When installed properly, the output should look like this:
    ```text
    Usage: tk3u8 [-h] [-q {original,uhd_60,uhd,hd_60,hd,ld,sd}] [--proxy PROXY]
                 [--wait-until-live] [--timeout TIMEOUT] [--log-level {DEBUG,ERROR}] 
                 [-v] username

    tk3u8 - A TikTok live downloader

    Positional Arguments:
      username              The username to be used for recording live stream

    Options:
      -h, --help            show this help message and exit
      -q {original,uhd_60,uhd,hd_60,hd,ld,sd}
                            Specify the quality of the video to download. Default: original
      --proxy PROXY         The proxy server to use for downloading. Sample format: 127.0.0.1:8080
      --wait-until-live     Let the program wait until the user goes live to start downloading stream
      --timeout TIMEOUT     Set the timeout in seconds before rechecking if the user is live.
      --log-level {DEBUG,ERROR}
                            Set the logging level (default: no logging if not used)
      -v, --version         Show the program's version
    ```

## Verifying Installation

In case that there are some problems during the installation, ensure that all requirements are properly installed. You can verify each one by running the following commands in your terminal or command prompt:

- **Python**
    ```sh
    python --version
    
    # Sample output
    Python 3.12.2
    ```

- **ffmpeg**
    ```sh
    ffmpeg -version

    # Sample output
    ffmpeg version 2024-11-11-git-96d45c3b21-full_build-www.gyan.dev Copyright (c) 2000-2024 the FFmpeg developers
    ...
    ```
    

- **uv**
    ```sh
    uv --version

    # Sample output
    uv 0.6.17 (8414e9f3d 2025-04-25)
    ```

- **Git**
    ```sh
    git --version
    
    # Sample output
    git version x.x.x
    ```

If any command fails or shows an error, revisit the installation steps for that requirement.

## See Also

- [Installation Guide](./installation)
- [Usage Guide](./usage)
- [Configuration Guide](./configuration)
- [Issues](./issues)
- ~~[API Reference]()~~
