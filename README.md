# EngMec · Manual Técnico Digital de Engenharia Mecânica

Ferramenta de **consulta técnica rápida** para Engenharia Mecânica, **gratuita, offline e em português**. Funciona como *Progressive Web App* (PWA) — pode ser instalada no computador ou telemóvel e usada sem ligação à internet.

Reúne num só sítio o que normalmente está espalhado por manuais pagos e PDFs dispersos.

## Funcionalidades

- **Normas técnicas** (ISO, EN, DIN, NP) com fichas, resumos e tabelas ilustrativas.
- **Guia de Normas (QA)** para maquinação e controlo de qualidade.
- **Calculadora ISO 286** — ajustamentos furo/veio, calculados pelas fórmulas da ISO 286-1, com diagrama de zonas de tolerância e esquema da montagem.
- **ISO 2768** — tolerâncias gerais, com validação passa/não passa.
- **Tolerâncias geométricas (GD&T)** — símbolos ISO 1101, significado e erros comuns.
- **Materiais** — aços, alumínios, cobre e ligas, plásticos técnicos (designação, composição, Rm, Re, dureza, densidade).
- **Processos de fabrico** — velocidades de corte por material e ferramenta, com calculadora v<sub>c</sub> → rotação.
- **Elementos de máquinas** — roscas, parafusos, porcas, chavetas, furos de passagem; seletor com esquema técnico e validação.
- **Perfis normalizados** — INP, IPE, UNP, HEA/HEB/HEM, com desenho 2D da secção.
- **Calculadoras** — ~16 ferramentas de dimensionamento, maquinação, transmissão, material, metrologia e impressão 3D.
- **Conversor de unidades**, pesquisa global, favoritos (exportar/importar) e ordenação/cópia nas tabelas.

## Instalação (como app)

A aplicação é uma PWA. Alojada em HTTPS, pode ser instalada pelo Chrome:

- **Computador:** ícone de instalar na barra de endereço, ou menu ⋮ → "Instalar aplicação".
- **Android:** menu ⋮ → "Instalar aplicação" / "Adicionar ao ecrã principal".

Depois da primeira abertura funciona **offline** (service worker).

## Como usar / alojar

Todos os ficheiros são estáticos. Basta servi-los juntos a partir de qualquer alojamento com HTTPS (GitHub Pages, Netlify, etc.):

```
index.html        → a aplicação (um único ficheiro)
manifest.json     → manifesto da PWA
sw.js             → service worker (offline + instalação)
icon-192.png      → ícone 192×192
icon-512.png      → ícone 512×512
```

Para GitHub Pages: Settings → Pages → *Deploy from branch* `main` / `/ (root)`.

## Rigor dos dados

- Os valores **oficiais** (ex.: ISO 286) são **calculados por fórmula**, não copiados de tabelas protegidas.
- Valores de materiais e de corte são **indicativos** (valores-guia típicos) e estão assinalados como tal.
- As edições das normas devem ser confirmadas nas fontes oficiais (ISO / CEN / IPQ).

## Estado

Projeto em desenvolvimento ativo. Sugestões e correções são bem-vindas.
