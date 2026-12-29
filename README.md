# PS5 Payloads — Fonte para Payload Manager

Feed personalizado em formato `ps5-payload-manager` para o **PS5 Payload Manager (itsPLK)**.
Firmware alvo: **14.10** (FPKG via kstuff + ShadowMount).

## Como usar

1. No Payload Manager: **Settings** → ativar **Multiple Payload Sources**.
2. **Manage Sources** → **Add a New Source**.
3. Colar a URL raw deste arquivo:
   `https://raw.githubusercontent.com/SEU-USUARIO/ps5-payloads/main/payloads.json`
4. Na aba de catálogo, instalar/atualizar os payloads.

## Ordem de uso (Autoload)

`kstuff → delay 5s → ShadowMount+` (ou HyperMount). O resto é disparado manualmente.

## Payloads incluídos

| # | Payload | Versão | Função |
|---|---------|--------|--------|
| 1 | Kstuff-NG p2k | 1.06.2 | Patch de kernel FPKG/FSELF (1.00–14.42). Carregar 1º. |
| 2 | ShadowMount+ | 1.7beta2 | Automount de backups. Carregar após o kstuff. |
| 3 | HyperMount | 0.1.0 | Montagem de jogos (pastas, imagens, USB, SMB/NAS). Alternativa ao ShadowMount. |
| 4 | ViceTuner | 2.4.3b | FPS unlocker / tuner. |
| 5 | Download Manager | latest | Gerenciador de download de pacotes (pt-BR). |
| 6 | RecompStore | 4.0 | Loja de homebrew. Requer ShadowMount+ 1.7b5+. |
| 7 | PS5 SMB Server | latest | Compartilhamento SMB (transferir sem pendrive). |
| 8 | nexHEN | 1.50 | HEN. ⚠️ Exige kernel exploit — sem KEX público no 14.10, provavelmente não funciona. |

## Observações

- **ShadowMount 1.7** é beta (fixada por exigência do RecompStore 4.0). Para estável, trocar a URL por `.../releases/latest/download/shadowmountplus.elf`.
- **HyperMount 0.1.0** é early access — testar antes de aposentar o ShadowMount.
- **nexHEN** incluído para uso futuro; hoje não roda no 14.10.
- O PS5 precisa estar online para baixar os payloads do GitHub.
