# PS5 Payloads — Fonte para Payload Manager

Feed personalizado (formato `ps5-payload-manager`) para o **PS5 Payload Manager (itsPLK)**.
Firmware alvo: **14.10** (FPKG via kstuff + ShadowMount). Todos os payloads aqui foram escolhidos por rodarem nesse firmware.

Cada payload tem ícone próprio (avatar do dev no GitHub) e descrição do que faz.

## Como usar

1. No Payload Manager: **Settings** → ativar **Multiple Payload Sources**.
2. **Manage Sources** → **Add a New Source**.
3. Colar a URL raw deste arquivo:
   `https://raw.githubusercontent.com/rebar-logic/ps5-payloads/main/payloads.json`
4. Na aba de catálogo, instalar/atualizar os payloads.

## Ordem de uso (Autoload)

`kstuff → delay 5s → ShadowMount+` (ou HyperMount). O resto é disparado manualmente.

## Payloads (19)

### Kernel
- **Kstuff-NG p2k** `1.06.2` — Patch de kernel FPKG/FSELF unificado (1.00–14.42). Carregar 1º.

### Mount
- **ShadowMount+** `1.7beta2` — Automount de backups/dumps. Carregar após o kstuff.
- **HyperMount** `0.1.0` — Montagem de jogos (pastas, imagens, USB, SMB/NAS). Alternativa ao ShadowMount.

### Store
- **RecompStore** `4.0` — Loja de homebrew. Requer ShadowMount+ 1.7b5+.

### Network
- **PS5 SMB Server** `latest` — Compartilha /data e /mnt na rede (transferir sem pendrive).
- **nanoDNS** `0.4a` — Bloqueia domínios da PSN e de update (protege o 14.10) e redireciona domínios.

### Tools
- **ViceTuner** `2.4.3b` — FPS unlocker / tuner (GTA VI, frame gen, VRR, ultrawide).
- **Download Manager** `latest` — Gerenciador de download de pacotes (pt-BR).
- **BFpilot** `0.5.2` — File manager no navegador (porta 5905) + editor de texto inline. Abre no Safari/iOS.
- **Date/Time Sync** `1.1.0` — Sincroniza o relógio via NTP (sem PSN o relógio desregula).
- **KeepAwake** `1.5.0` — Impede o console de dormir durante downloads/instalações.
- **Disk Space Analyzer** `1.6.2` — Mostra o que ocupa o SSD.
- **Cooling & System Center Pro** `2.17.7` — Controle de ventoinha, temperatura e sistema.
- **HearBridge** `1.5.3` — Áudio Bluetooth A2DP (fone/caixa BT no PS5).
- **unrar** `1.4.0` — Extrai `.rar` no console.
- **aria2** `1.37.0-3` — Gerenciador/acelerador de download multi-conexão.
- **CheatRunner** `0.18.2` — Cheats/trainers. Não vem com cheats: baixe pela página Sources do app.
- **MAP (GTA VI Mod Menu)** `1.0.5-14.42-v2` — Mod menu de GTA VI (build 14.42, v2). Repo arquivado, sem updates futuros.

### Backup
- **PS5Save** `v4` — Backup e gerenciamento dos saves.

### System & Jailbreak
- **nexHEN** `1.50` — Homebrew Enabler. ⚠️ Exige kernel exploit — pode não funcionar no 14.10 (guardado para uso futuro).

## Observações

- **ShadowMount 1.7** é beta (fixada por exigência do RecompStore 4.0). Para estável, trocar a URL por `.../releases/latest/download/shadowmountplus.elf`.
- **HyperMount 0.1.0** é early access — testar antes de aposentar o ShadowMount.
- **CheatRunner** lê cheats de `/data/cheatrunner/cheats` (formatos `.mc4`, `.shn`, `.json`); baixe coleções pela página Sources (HEN Cheats Collection recomendada).
- Os ícones usam o avatar do dev no GitHub (`https://github.com/<dev>.png`); se algum não carregar, o app volta pro ícone padrão.
- O PS5 precisa estar online para baixar os payloads e os ícones.
