# NEXUS MEDIA — Site de Download (HTML puro, sem npm)

Site oficial de apresentação e download do **NEXUS MEDIA**, com plano de fundo em vídeo animado, estética Dark Romance, detecção automática de plataforma, equalizador interativo Web Audio e seletor vivo dos 3 temas-assinatura (**Dark Romance**, **Johan Liebert** e **BLUE — OCEANO**).

## Como funciona sem npm

O arquivo `index.html` é 100% independente (HTML + CSS + JavaScript puros). Basta publicar a pasta `dist/` (ou copiar `index.html` junto com as pastas `assets/` e `downloads/` do `public/`).

```
nexus-media-download/
├── index.html                                         # Site completo (zero npm)
├── assets/
│   ├── bg-poster.jpg                                  # Capa instantânea do vídeo
│   └── aistudio/
│       └── mikasa-gothic-attack-on-titan-moewalls-com_04ed8683.mp4
├── downloads/                                         # Coloque seus instaladores aqui
│   ├── nexus-media.apk                                # Android
│   ├── nexus-media-setup.exe                          # Windows
│   ├── nexus-media.deb                                # Linux (Debian/Ubuntu)
│   ├── nexus-media.AppImage                           # Linux portátil
│   └── nexus-media.ipa                                # iOS (ou use link TestFlight)
├── robots.txt
├── sitemap.xml
└── README.md
```

## Onde colocar seus arquivos

### Opção 1 — Arquivos locais (pasta `downloads/`)
Coloque os instaladores dentro de `public/downloads/` (no build final eles ficam em `dist/downloads/`) com os nomes exatos listados acima. Os botões do site já apontam automaticamente para `./downloads/...`.

### Opção 2 — Links externos (GitHub Releases, CDN, TestFlight)
Abra o `index.html` e edite apenas o bloco `RELEASE_CONFIG` no início da tag `<script>`:
- `version`: número da versão exibido em todo o site (ex: `'v1.2.0'`)
- `url`: URL local (`./downloads/...`) ou link externo (`https://...`)
- `external`: defina como `true` para links externos como TestFlight (remove `download` e abre em nova aba)
- `sha256`: hash real do arquivo para aparecer na tabela copiável de verificação
- `size`: texto opcional do requisito ou tamanho (ex: `'48 MB · Android 8.0+'`)

## Recursos incluídos
- Plano de fundo em vídeo 4K em loop com capa leve (`bg-poster.jpg`), controles de pausar/animar e 3 modos de intensidade (`Cinema`, `Equilibrado`, `Foco`).
- Escurecimento progressivo ao rolar para manter leitura confortável sem perder o vídeo de fundo.
- Detecção automática do sistema operacional (destaca o card certo e adapta o botão principal do topo).
- Filtro por categoria (`Todas`, `Desktop`, `Mobile`, `Web / PWA`) e card do Web Player instalável (`https://nexusmedia.surge.sh/`).
- Equalizador interativo de 10 bandas com curva dinâmica, 5 presets e tom de teste real via Web Audio API.
- Troca ao vivo entre os temas **Dark Romance**, **Johan Liebert** e **BLUE — OCEANO**.
- Guia de instalação em abas por sistema operacional (com comando copiável para Linux AppImage).
- Tabela copiável de integridade SHA-256, estrutura da pasta `downloads/` recolhível e FAQ acessível.
