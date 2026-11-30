# Branches do my-dotfiles

O my-dotfiles nasceu como a config do i3 e virou um laboratório: cada sistema
e cada gerenciador de janelas ganhou uma branch. Em 29/11/2026 elas foram
arquivadas e a lista ficou só com o que está em uso.

## Em uso

| Branch | O que é |
|---|---|
| `master` | Este índice e a config original do i3 (Everforest, OpenBSD, 11/11) |
| `debian-i3` | Conceito do i3 no Debian com as cores, a fonte e os apps do dwm-config |
| `arquivo` | Guarda a história de todas as branches antigas (abaixo) |

## Onde está cada setup hoje

| Setup | Repositório |
|---|---|
| dwm (Gruvbox, destaque `#9d0006`) | [dwm-config](https://github.com/snake-outerheaven/dwm-config) |
| cwm | [cwm-config](https://github.com/snake-outerheaven/cwm-config) |

## Branches arquivadas

Todos os commits continuam no repositório, dentro da branch `arquivo`.
Para trazer uma de volta:

```sh
git fetch origin arquivo
git branch NOME SHA
```

| Branch | SHA | Última mudança | Sistema | Gerenciador |
|---|---|---|---|---|
| `bsd-i3` | `ffaf1bb1364a` | 18/11 | OpenBSD | i3 |
| `openbsd-cwm-v2` | `4d80f78c03a5` | 19/11 | OpenBSD | cwm (virou o cwm-config) |
| `openbsd-cwm` | `e83aab4b9e30` | 16/11 | OpenBSD | cwm |
| `netbsd-ctwm` | `8565efc775eb` | 15/11 | NetBSD | ctwm |
| `openbsd-fvwm` | `d3cf0f78f294` | 15/11 | OpenBSD | fvwm |
| `openbsd-i3` | `c69754a59be0` | 15/11 | OpenBSD | i3 Tango |
| `xfce` | `93366dcbfb4c` | 12/11 | OpenBSD | Xfce + cwm |
| `openbsd` | `035d2ee2f2b9` | 12/11 | OpenBSD | cwm |
| `sway` | `205a69d936dd` | 01/11 | Debian | sway (Wayland) |
| `freebsd` | `48109fb234ba` | 01/11 | FreeBSD | i3 |
