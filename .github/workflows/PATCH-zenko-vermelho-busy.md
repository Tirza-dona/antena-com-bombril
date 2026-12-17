# Patch Zenko — cor predominante vermelha + logo grande no carregamento

Serve pra Omega (skin em `1080i/`) e Piers (skin em `xml/`) — o passo acha o caminho sozinho.

## Onde colar
No arquivo `.github/workflows/build-kodi.yml`, logo DEPOIS do passo **"Apply custom splash screen"** (Ctrl+F nesse nome, vá até o fim dele), cole o bloco abaixo como um passo novo. Junto, envie pra pasta `kodi-config/` do repo:
- `busy-anjo.png` — a logo do anjo (fundo transparente, 1024px)
- `DialogBusy-zenko.xml` — a tela de carregamento nova (preparada pela BRUNai)
- `addons.txt` — versão nova, só com os repositórios BrazucaPlay + Vikings (substitui o atual)

## O que o patch faz
1. **Azul → vermelho Zenko** nos códigos da skin Estuary (`colors/defaults.xml`):
   fundo principal vira vinho escuro (FF6B1414, o tom do tema maroon que já existe no Estuary),
   destaque de foco vira o vermelho do sol da logo (FFE01E26), cabeçalhos de diálogo em vermelho escuro.
   O dourado de "selecionado" (FFFB70F) fica — combina com o brilho da logo.
2. **Spinner → anjo grande**: copia `busy-anjo.png` pra mídia da skin e troca o `DialogBusy.xml` inteiro
   pelo preparado: logo com 540px de largura no centro (antes eram 3 espirais de 80/50/30px girando),
   sem girar — só um pulso suave de opacidade, pra dar pra ver os detalhes (asas, barba, ossinhos).

## Bloco pra colar no workflow
```yaml
      - name: Zenko theme (vermelho) + busy logo (anjo)
        run: |
          set -euo pipefail
          SKIN=~/kodi/addons/skin.estuary
          COLORS="$SKIN/colors/defaults.xml"
          if [ -f "$COLORS" ]; then
            sed -i 's|<color name="primary_background">[^<]*</color>|<color name="primary_background">FF6B1414</color>|' "$COLORS"
            sed -i 's|<color name="secondary_background">[^<]*</color>|<color name="secondary_background">33C40300</color>|' "$COLORS"
            sed -i 's|<color name="dialog_header_tint">[^<]*</color>|<color name="dialog_header_tint">FF7A0D16</color>|' "$COLORS"
            sed -i 's|<color name="button_focus">[^<]*</color>|<color name="button_focus">FFE01E26</color>|' "$COLORS"
            sed -i 's|<color name="button_alt_focus">[^<]*</color>|<color name="button_alt_focus">80E01E26</color>|' "$COLORS"
            echo "Cores Zenko aplicadas:"
            grep -E 'primary_background|secondary_background|dialog_header_tint|button_focus|button_alt_focus' "$COLORS"
          else
            echo "AVISO: defaults.xml nao achado em $COLORS"
          fi
          if [ -f "${{ github.workspace }}/kodi-config/busy-anjo.png" ]; then
            mkdir -p "$SKIN/media"
            cp "${{ github.workspace }}/kodi-config/busy-anjo.png" "$SKIN/media/busy-anjo.png"
            for d in "$SKIN/xml" "$SKIN/1080i"; do
              if [ -d "$d" ] && [ -f "${{ github.workspace }}/kodi-config/DialogBusy-zenko.xml" ]; then
                cp "${{ github.workspace }}/kodi-config/DialogBusy-zenko.xml" "$d/DialogBusy.xml"
                echo "DialogBusy Zenko aplicado em $d/DialogBusy.xml"
              fi
            done
          else
            echo "AVISO: busy-anjo.png nao achado em kodi-config/"
          fi
```

## Conferência no log do build
Procure no log: `Cores Zenko aplicadas:` com os códigos FF6B1414 / FFE01E26 e
`DialogBusy Zenko aplicado em ...`. Se aparecer AVISO, o build continua (não quebra) —
a gente corrige no próximo, sem perder o APK.
