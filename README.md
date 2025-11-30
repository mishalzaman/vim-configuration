# .vimrc

```
" --- Global Settings ---
syntax on 
filetype plugin indent on 

" --- NERDTree Configuration ---
packadd nerdtree
nnoremap <C-n> :NERDTreeToggle<CR>

" --- C++ Highlighting (Optional for non-standard extensions) ---
autocmd BufNewFile,BufRead *.hxx set filetype=cpp

" --- CMake Highlighting ---
autocmd BufNewFile,BufRead CMakeLists.txt set filetype=cmake
autocmd BufNewFile,BufRead *.cmake set filetype=cmake

" --- Tmux Window Renaming ---

if exists('$TMUX')
    " 1. On entering a file, rename the tmux window to the filename
    autocmd BufEnter * if !empty(expand("%")) | call system('tmux rename-window "' . expand("%:t") . '"') | endif

    " 2. When quitting Vim, reset the window name to generic automatic naming (e.g., 'zsh', 'bash')
    autocmd VimLeave * call system('tmux set-window-option automatic-rename on')
endif
```

# .tmux.conf

```
unbind r
bind r source-file ~/.tmux.conf

set -g prefix C-s

# act like vim
setw -g mode-keys vi

# Move to panes
bind-key Left select-pane -L
bind-key Down select-pane -D
bind-key Up select-pane -U
bind-key Right select-pane -R

# Split panes
bind C-v split-window -v  # Prefix + Ctrl + v
bind C-s split-window -h  # Prefix + Ctrl + s

# List of plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'christoomey/vim-tmux-navigator'
set -g @plugin 'dracula/tmux'

# -- Plugin Settings (Must be BEFORE the run command) --

set -g @dracula-show-powerline true
set -g @dracula-fixed-location "Toronto,ON"
set -g @dracula-plugins "weather"
set -g @dracula-show-flags true
set -g @dracula-show-left-icon session
set -g status-position bottom

set -g allow-rename on 
set -g set-titles on
set -g set-titles-string '#S:#I:#W'

# -- Initialize TMUX plugin manager (Must be the VERY LAST line) --
run '~/.tmux/plugins/tpm/tpm'
```
