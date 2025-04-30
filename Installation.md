## Requirements
- Windows OS
- Python `>=3.10.0`
- Git
- uv

## Installation
1. Install Python 3.10.0 or above. Ensure `Add Python x.x to PATH` is checked.
2. Install [Git](https://git-scm.com/downloads/win).
3. Install uv, through `pip` command or via [Standalone installer](https://docs.astral.sh/uv/getting-started/installation/#standalone-installer).
    ```sh
    pip install uv
    ```
4. Clone this repository using Git.
    ```sh
    git clone https://github.com/Scoofszlo/tk3u8.git
    ```
5. Change the current directory to the project's folder.
    ```sh
    cd tk3u8
    ```
6. Use the latest published release. (Skip this step if you want to use all of latest changes and updates from this repository.)
    ```sh
    git checkout tags/v0.1.1
    ```
7. Run the program.
    ```sh
    uv run -m tk3u8 -h
    ```