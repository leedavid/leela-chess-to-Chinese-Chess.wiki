!wget https://github.com/leedavid/leela-chess-to-Chinese-Chess/raw/master/lc0/ggzero_bash.sh && chmod 777 ggzero_bash.sh && ./ggzero_bash.sh

from IPython.display import clear_output

clear_output()

!./ggzero_linux --user '佳佳象棋' --password '123456' >/dev/null

# 共四行代码，复制粘贴到 colab 笔记本就可以跑谱训练