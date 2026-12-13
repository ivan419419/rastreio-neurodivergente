# Configuração Android — Rastreio Neurodivergente

- **Application ID / package name (fixo):** `com.ivan419419.rastreioneurodivergente`
- **Versão inicial planejada:** `1.0.0` (`versionCode` 1)
- **Tipo:** Trusted Web Activity (TWA) via Bubblewrap
- **PWA / URL inicial planejada:** `https://ivan419419.github.io/rastreio-neurodivergente/`
- **Web Manifest:** `https://ivan419419.github.io/rastreio-neurodivergente/manifest.webmanifest`
- **Política de privacidade:** `https://ivan419419.github.io/rastreio-neurodivergente/privacy.html`

`TWA-MANIFEST-DRAFT.json` registra parâmetros preliminares para Bubblewrap. Ainda não foi validado por `bubblewrap init` nem construído: o PWA desta branch ainda precisa ser aprovado e disponibilizado no host final antes da validação TWA.

## Antes de gerar a release

1. Validar o PWA já publicado e aprovado no host final, sem publicar alterações antes de aprovação do proprietário.
2. Executar Bubblewrap contra o manifest público e confirmar pacote, URL, ícones, escopo, orientação e nome.
3. Gerar uma chave de assinatura/upload em ambiente seguro; não incluir keystore, alias secreto ou senhas no GitHub nem em arquivo versionado.
4. Calcular o SHA-256 do certificado e publicar `/.well-known/assetlinks.json` no host aprovado, declarando o package ID fixo acima.
5. Conferir Digital Asset Links, TWA e build em dispositivo/emulador antes de produzir AAB assinado e APK debug.

Nenhuma chave nem senha foi gerada ou salva neste repositório. Nenhum AAB/APK foi produzido ou publicado.
