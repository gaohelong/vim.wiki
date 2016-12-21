-----------------------------------------------------------------------------------------------------------
◆ .vim
-----------------------------------------------------------------------------------------------------------
目录大致结构：
    .vim/doc/
    .vim/plugin/
    .vim/autoload/
    ……
----------------
ctrl + ww #切换窗口.
------
注：vim插件安装按照各插件的说明安装即可，导入到vim则使用如下方式（既方便有快捷），例如：
cd ~/.vim/autoload/ctrlp
sudo cp -r * ~/.vim/
----------------
1、vim-plug -> https://github.com/junegunn/vim-plug
------
使用vim-plug来管理插件，vim-plug能够选择branch，执行插件初始命令, 延迟加载插件等功能
:PlugInstall     install
:PlugUpdate      update
:PlugClean       remove plugin not in list

安装插件例如：
:PlugInstall ctrlp-funky
------
2、ctrlp.vim -> http://kien.github.io/ctrlp.vim/
------
在知道文件名的情况下，使用ctrl + p打开此插件，输入文件名，实则是文件名开头几个字母就可以快速打开文件。
ps：如果当前的文件已经保存好，那么会直接替换成搜索到的文件，如果没有保存的，会进行窗口的分隔类似与sp的命令。
所以在对比文件的情况下我一般会用vsp来分割窗口或者tabnew一个新的tab，再打开新的文件。
---
#唤醒命令.
#ctrl + p
------
3、NERDTree->https://github.com/scrooloose/nerdtree
------
NERD_tree.vim 主要功能是一款文件浏览器，可以查看文件目录结构打开相应的文件。
(注：尝试了好多种方式都不行->最后把nerdtree文件夹里面的所有东西移到~/.vim/中去就好了.)
---
#唤醒命令.
自定义的F3
------
4、ctrlp-funky->https://github.com/tacahiroy/ctrlp-funky
------
◆ 当前文件内查找使用ctrlp-funky.
CtrlP插件，类似go to definition的功能。
---
◆ 全局查找使用grep.
grep -on 'function api_' -R
---
#唤醒命令.
:CtrlPFunky
------
5、ctrlsf.vim -> https://github.com/dyng/ctrlsf.vim
------
CtrlSF插件，提供sublime类似的grep搜索
---
自己从git clone然后替换.
sudo git clone https://github.com/dyng/ctrlsf.vim.git ~/.vim/bundle/ctrlsf
cd ~/.vim/bundle/ctrlsf
sudo cp -r * ~/.vim/
注：依赖->the_silver_searcher(下面的6)->ag(下面的7)
---
#唤醒命令.
:CtrlSF 
------
6、the_silver_searcher -> https://github.com/ggreer/the_silver_searcher
------
代码搜索工具类似于ACK。
------
7、rking/ag.vim -> https://github.com/rking/ag.vim
------
提供快速grep功能
------
8、vim-fuzzysearch -> https://github.com/ggVGc/vim-fuzzysearch
------
模糊查找的功能
---
#唤醒命令.
:FuzzySearch
------
9、bling/vim-airline -> https://github.com/vim-airline/vim-airline
------
状态栏，buffer兰美化
------
10、fonts -> https://github.com/powerline/fonts
------

------
11、vim-airline-themes -> https://github.com/vim-airline/vim-airline-themes
------
buffer兰美化主题.
-
serene
base16_google
badwolf
------
12、powerline -> https://github.com/powerline/powerline
------

------
13、alvan/vim-closetag
------
自动关闭html, xml标签
------
14、terryma/vim-multiple-cursors -> https://github.com/terryma/vim-multiple-cursors
------
多光标操作
------
通过按 Ctrl + n 来多重选取
---
C-V、C-G（选中一列）
C-N（多行光标）
Shift-I插入一个“，然后将光标移到后面，再输入”和，。
------

------
15、
------

------
16、
------

------
17、
------

------
18、
------

-----------------------------------------------------------------------------------------------------------
◆ .vimrc
-----------------------------------------------------------------------------------------------------------
"设置环境变量(所有插件都可以这样引用).
set runtimepath^=~/.vim/bundle/ag "引入ag
set runtimepath^=~/.vim/bundle/vim-airline-themes "引入ariline-themes

"设置缩进.
set tabstop=4
set softtabstop=4
set shiftwidth=4
set autoindent
set cindent
set expandtab

"nerdtree.
map <F3> :NERDTreeMirror<CR>
map <F3> :NERDTreeToggle<CR>
let g:NERDTreeDirArrowExpandable = '▸'
let g:NERDTreeDirArrowCollapsible = '▾'


"ctrlp.
set runtimepath^=~/.vim/bundle/ctrlp.vim

"ctrlp-func.
nnoremap <Leader>fu :CtrlPFunky<Cr>
"narrow the list down with a word under cursor
nnoremap <Leader>fU :execute 'CtrlPFunky ' . expand('<cword>')<Cr>
let g:ctrlp_funky_matchtype = 'path'
let g:ctrlp_funky_syntax_highlight = 1

"主题.
"colorscheme peachpuff
colorscheme desert

"语法.
syntax enable
syntax on

"vim-plug.
" Specify a directory for plugins (for Neovim: ~/.local/share/nvim/plugged)
call plug#begin('~/.vim/plugged')

" Make sure you use single quotes

" Shorthand notation; fetches https://github.com/junegunn/vim-easy-align
Plug 'junegunn/vim-easy-align'

" Any valid git URL is allowed
Plug 'https://github.com/junegunn/vim-github-dashboard.git'

" Multiple Plug commands can be written in a single line using | separators
Plug 'SirVer/ultisnips' | Plug 'honza/vim-snippets'

" On-demand loading
Plug 'scrooloose/nerdtree', { 'on':  'NERDTreeToggle' }
Plug 'tpope/vim-fireplace', { 'for': 'clojure' }

" Using a non-master branch
Plug 'rdnetto/YCM-Generator', { 'branch': 'stable' }

" Using a tagged release; wildcard allowed (requires git 1.9.2 or above)
Plug 'fatih/vim-go', { 'tag': '*' }

" Plugin options
Plug 'nsf/gocode', { 'tag': 'v.20150303', 'rtp': 'vim' }

" Plugin outside ~/.vim/plugged with post-update hook
Plug 'junegunn/fzf', { 'dir': '~/.fzf', 'do': './install --all' }

" Unmanaged plugin (manually installed and updated)
Plug '~/my-prototype-plugin'

" Initialize plugin system
call plug#end()

"ctrlsf.
let g:ctrlsf_ackprg = 'ag'
let g:ctrlsf_auto_close = 0
let g:ctrlsf_case_sensitive = 'no'
let g:ctrlsf_context = '-B 5 -A 3'
let g:ctrlsf_default_root = 'project'
let g:ctrlsf_extra_backend_args = {
    \ 'pt': '--home-ptignore'
    \ }
let g:ctrlsf_mapping = {
    \ "next": "n",
    \ "prev": "N",
    \ }
let g:ctrlsf_populate_qflist = 1
let g:ctrlsf_regex_pattern = 1
let g:ctrlsf_position = 'bottom'
let g:ctrlsf_winsize = '30%'

"ag.
let g:ag_prg="<custom-ag-path-goes-here> --vimgrep"
let g:ag_working_path_mode="r"

"the_silver_searcher.
let g:ackprg = 'ag --nogroup --nocolor --column'

"airline.
set laststatus=2
let g:airline#extensions#tabline#enabled = 1
let g:airline#extensions#tabline#left_sep = ' '
let g:airline#extensions#tabline#left_alt_sep = '|'
"let g:airline_powerline_fonts = 1
let g:airline_powerline_fonts = 'Symbol Neu Powerline'

"airline-theme.
let g:airline_theme='badwolf'

"vim-multiple-cursors.
let g:multi_cursor_use_default_mapping=0
"Default mapping
let g:multi_cursor_next_key='<C-n>'
let g:multi_cursor_prev_key='<C-p>'
let g:multi_cursor_skip_key='<C-x>'
let g:multi_cursor_quit_key='<Esc>'

"let g:multi_cursor_start_key='<C-n>'
"let g:multi_cursor_start_word_key='g<C-n>'
nnoremap <silent> <M-j> :MultipleCursorsFind <C-R>/<CR>
vnoremap <silent> <M-j> :MultipleCursorsFind <C-R>/<CR>
-----------------------------------------------------------------------------------------------------------