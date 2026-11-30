# debian-i3 (conceito)

i3 no Debian 13 usando o que já foi construído no
[dwm-config](https://github.com/snake-outerheaven/dwm-config): Gruvbox dark com
destaque faded red `#9d0006`, Cascadia Code e os mesmos apps.

É um conceito: foi testado no Xvfb, não numa máquina real.

## Depende do dwm-config instalado

| Usa | De onde vem |
|---|---|
| `/usr/local/share/dwm-config/dunstrc` | notificações |
| `/usr/local/share/dwm-config/Xresources` | cores do terminal |
| `/usr/local/libexec/dwm-config/midia` | teclas de volume e brilho |
| `st` | terminal compilado pelo dwm-config |

## Aplicar

```sh
sudo apt install i3-wm i3status
stow --no-folding -t ~ i3 i3status
```

## Atalhos (Alt, como no dwm)

| Atalho | Faz |
|---|---|
| `Alt+p` | dmenu |
| `Alt+Shift+Enter` | terminal (st) |
| `Alt+Shift+c` | fecha a janela |
| `Alt+h/j/k/l` ou setas | move o foco |
| `Alt+Shift+h/j/k/l` | move a janela |
| `Alt+1..9` / `Alt+Shift+1..9` | vai para a área / manda a janela para a área (I a IX) |
| `Alt+w` / `Alt+s` / `Alt+e` | abas / pilha / lado a lado |
| `Alt+f` | tela cheia |
| `Alt+r` e depois `h/j/k/l` | redimensiona (`Esc` sai) |
| `Alt+Shift+x` | bloqueia a tela |
| `Alt+Shift+r` / `Alt+Shift+q` | reinicia o i3 / sai |

Nenhum atalho usa `;`: funciona igual no teclado US (notebook) e no ABNT2 (PC).
