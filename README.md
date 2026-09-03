# vim-configuration

My vim setup: NERDTree file explorer, Dracula theme, truecolor, fzf fuzzy search, and tab navigation.

## Dependencies

Install these first (all user-space, no `sudo` required):

```bash
# NERDTree (file explorer)
git clone --depth 1 https://github.com/preservim/nerdtree.git ~/.vim/pack/vendor/start/nerdtree
vim -u NONE -es -c "helptags ~/.vim/pack/vendor/start/nerdtree/doc" -c q

# Dracula colorscheme for vim
git clone --depth 1 https://github.com/dracula/vim.git ~/.vim/pack/vendor/start/dracula

# vim-polyglot (extended language syntax highlighting)
git clone --depth 1 https://github.com/sheerun/vim-polyglot.git ~/.vim/pack/vendor/start/vim-polyglot

# fzf (fuzzy finder binary + shell integration)
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --bin --key-bindings --completion --no-update-rc
echo '[ -f ~/.fzf.bash ] && source ~/.fzf.bash' >> ~/.bashrc   # or ~/.zshrc

# fzf.vim (fzf commands inside vim)
git clone --depth 1 https://github.com/junegunn/fzf.vim.git ~/.vim/pack/vendor/start/fzf.vim
```

Then copy `.vimrc` below into your home directory.

> Content search across files (`:Rg` in fzf.vim) additionally needs `ripgrep` (`sudo apt install ripgrep`) — not included above since it requires root.

## .vimrc

```vim
" --- Global Settings ---
syntax on
filetype plugin indent on

" --- Truecolor + Colorscheme ---
if has('termguicolors')
    set termguicolors
endif
set background=dark
colorscheme dracula

" --- NERDTree Configuration ---
packadd nerdtree
nnoremap <C-n> :NERDTreeToggle<CR>

" --- Fuzzy Search (fzf) ---
set rtp+=~/.fzf
nnoremap <C-p> :Files<CR>
nnoremap <Leader>b :Buffers<CR>
nnoremap <Leader>l :Lines<CR>
let g:fzf_layout = { 'down': '40%' }

" --- Tab Switching ---
nnoremap <Tab> :tabnext<CR>
nnoremap <S-Tab> :tabprevious<CR>
function! s:OpenTabSameDir()
    let l:dir = exists('b:netrw_curdir') ? b:netrw_curdir : expand('%:p:h')
    execute 'tabedit ' . fnameescape(l:dir)
endfunction
nnoremap <C-t> :call <SID>OpenTabSameDir()<CR>
nnoremap <C-c> :call <SID>OpenTabSameDir()<CR>
nnoremap <Leader>1 1gt
nnoremap <Leader>2 2gt
nnoremap <Leader>3 3gt
nnoremap <Leader>4 4gt
nnoremap <Leader>5 5gt
nnoremap <Leader>6 6gt
nnoremap <Leader>7 7gt
nnoremap <Leader>8 8gt
nnoremap <Leader>9 9gt

" --- C++ Highlighting (Optional for non-standard extensions) ---
autocmd BufNewFile,BufRead *.hxx set filetype=cpp

" --- CMake Highlighting ---
autocmd BufNewFile,BufRead CMakeLists.txt set filetype=cmake
autocmd BufNewFile,BufRead *.cmake set filetype=cmake
```

## Key Bindings

### vim

| Key | Action |
|---|---|
| `Ctrl-n` | Toggle NERDTree file explorer |
| `Ctrl-p` | Fuzzy find files (fzf) |
| `\b` (Leader b) | Fuzzy find open buffers (fzf) |
| `\l` (Leader l) | Fuzzy search lines in current file (fzf) |
| `Tab` | Next tab |
| `Shift-Tab` | Previous tab |
| `Ctrl-t` | New tab, opened in current file's directory |
| `Ctrl-c` | Same as `Ctrl-t` — new tab in current file's directory |
| `\1` ... `\9` (Leader 1-9) | Jump directly to tab number 1-9 |
| `gt` / `gT` | Next / previous tab (vim built-in) |
| `{n}gt` | Jump to tab number `n` (vim built-in) |
| `Ctrl-f` / `Ctrl-b` | Page down / up (vim built-in) |
| `Ctrl-d` / `Ctrl-u` | Half page down / up (vim built-in) |

**NERDTree (when focused):**

| Key | Action |
|---|---|
| `Enter` / `o` | Open file / expand directory |
| `t` | Open file in a new tab |
| `i` / `s` | Open in horizontal / vertical split |
| `m` | Menu — create/delete/rename files |
| `R` | Refresh tree |
| `?` | Toggle help |

### Shell (fzf, once `~/.fzf.bash` is sourced)

| Key | Action |
|---|---|
| `Ctrl-r` | Fuzzy search command history |
| `Ctrl-t` | Fuzzy find files, insert path at cursor |
| `Alt-c` | Fuzzy cd into a subdirectory |
