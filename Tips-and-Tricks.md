## Display markdown notes formatted in terminal

1. install [mdv][1]
2. make a wrapper `/usr/local/sbin/mdless`
    ```bash
    #!/bin/zsh
    # https://superuser.com/questions/1059781/what-exactly-is-in-bash-and-in-zsh
    /usr/bin/less -R -c =(mdv "$1")
    # /usr/bin/less -R -c =(mdv -A "$1") # light background (not yet supported)
    ```
3. set it in `~/.snclirc`
    ```
    cfg_pager = /usr/local/sbin/mdless
    ```

(Thanks to [@s5unty](https://github.com/s5unty))


[1]: https://github.com/axiros/terminal_markdown_viewer