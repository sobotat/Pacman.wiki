
### How to run on Linux

1. Use install script
    ```bash
    $ ./install.sh
    ```
2. Run it
   ```bash
   $ cd build
   $ ./pacman
   ```
<details>
<summary>Manualy</summary>

1. Install SDL libs:
    - Debian, Ubuntu:
        ```bash
        $ sudo apt install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev
        ```
2. Build it
    ```bash
    $ make
    ```

3. Run it
    ```bash
    $ ./pacman
    ```
</details>

### How to run on Windows 11

1. Install **wsl** in Powershell
    ```bash
    C:\> wsl --install
    ```

2. Install **Ubuntu**
   ```bash
    C:\> wsl --install -d Ubuntu
   ```

3. Run **wsl**, after that you will have full Ubuntu terminal
   ```bash
    C:\> wsl
   ```