

## Config tmux default settings
```bash
vi ~/.tmux.conf
```

Add the following:
```
set -g mouse on
set-option -g history-limit 1000000
```

Enter the tmux session
```basg
tmux
```

After you have all tmux output, write them into a log file
```bash
tmux capture-pane -S -; tmux save-buffer tmuxLog.log; tmux delete-buffer
```

## Tmux command


Ctrl B + D

```bash
tmux attach -t 
```

```bash
tmux list-session
tmux attach -t <session id>
```

