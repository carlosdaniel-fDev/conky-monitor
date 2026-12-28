# Conky Monitor

Monitor de sistema (HUD) com Conky para Linux, com foco no consumo de energia em watts.

## O que monitora

- CPU: uso e consumo em watts (via RAPL)
- GPU NVIDIA: uso, VRAM, temperatura e watts (via `nvidia-smi`)
- Consumo total (CPU + GPU)
- Inicialização automática com o sistema, sem usar sudo no Conky

## Arquivos

- `conky.conf` — configuração do HUD
- `watts_root.sh` — script que coleta o consumo da CPU (o Pop!_OS bloqueia o acesso RAPL para usuários comuns; o Conky apenas lê arquivos temporários em `/tmp`)
- `watts.service` e `watts.timer` — unidades systemd que executam a coleta periodicamente

## Instalação / restauração

1. Copie a pasta `conky` para `~/.config/`
2. Copie `watts_root.sh` para `/usr/local/bin/`
3. Copie `watts.service` e `watts.timer` para `/etc/systemd/system/`
4. Execute `systemctl daemon-reload` e `systemctl enable --now watts.timer`
5. Inicie o Conky: `conky -c ~/.config/conky/conky.conf`

## Compatibilidade

Feito e testado em Pop!_OS (GNOME, x86_64) com AMD Ryzen 5 5600 e NVIDIA GeForce RTX 3060. Compatível com AMD Ryzen (Zen), NVIDIA RTX e distros baseadas em Ubuntu. Não testado em GPU AMD nem em Wayland puro.

Detalhes completos no arquivo `README.txt` deste repositório.
