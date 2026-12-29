# Ferrabisk Estúdio — Ferramentas

| Ferramenta | Arquivo |
|---|---|
| **Sorteio de Briefing** — gera briefings aleatórios de marca, de arquitetura ou dos dois integrados, prontos para imprimir | `sorteio-briefing.html` |
| **Diagnóstico de Marca** — diagnóstico e criação de marcas (guia abaixo) | `index.html` |

---

## Sorteio de Briefing (`sorteio-briefing.html`)

Laboratório de experimentação criativa do Ferrabisk Estúdio. Abra o arquivo no navegador (sem instalação), escolha o **cartucho** e aperte **Sortear**. Os sorteios de marca e de arquitetura são separados, e o cartucho integrado junta os dois num só projeto.

| Cartucho | O que sorteia |
|---|---|
| **MRC · Marca** | Os 6 módulos de marca (abaixo) |
| **EXP · Marca expresso** | Só produto, nome e paleta |
| **ARQ · Arquitetura** | Os 5 módulos de arquitetura (abaixo) |
| **INT · Marca + arquitetura** | Os 11 módulos, com os temas alinhados (veja abaixo) |

### Módulos de marca
1. **Produto**: 55 negócios de 10 segmentos, com descrição.
2. **Nome da marca**: 90 nomes inventados, com monograma.
3. **Paleta**: gerada na hora a partir de qualquer cor do espectro, com um matiz base de 0 a 360°, 8 esquemas harmônicos e 8 perfis de cor. São 5 cores com HEX e o papel de cada uma.
4. **Grafismos**: 28 linguagens gráficas, com prévia desenhada nas cores da paleta.
5. **Referência**: 38 movimentos e escolas visuais.
6. **Tipografia**: qualquer uma das 1.835 famílias do Google Fonts com acentos do português, combinada com uma fonte de texto.

### Módulos de arquitetura
1. **Programa**: 61 tipologias em 17 áreas de atuação. São elas: residencial, habitação social, comercial, corporativa, institucional, cultural, saúde, hotelaria, interiores, paisagismo, urbanismo, restauro e patrimônio, efêmera e cenografia, industrial, esporte, rural e luminotécnica. Cada tipologia traz um programa de necessidades com ambientes e m² e um porte (compacto, médio ou ampliado).
2. **Cliente**: 19 contratantes públicos, comunitários e privados, compatíveis com a tipologia, com padrão de obra, orçamento estimado e prazos.
3. **Sistema construtivo**: 14 sistemas, com vantagem e ponto de atenção.
4. **Materialidade**: 20 conjuntos de materiais e uma paleta de cores do espaço.
5. **Referência**: 28 movimentos e escolas de arquitetura e paisagismo.

O recibo de arquitetura traz:
- o quadro de áreas, com área útil, circulação e área construída;
- o orçamento referencial por m² e os prazos de projeto e obra;
- as normas aplicáveis (NBR 9050, Bombeiros, RDC 50, NBR 15575, IPHAN etc., conforme a área);
- duas metas de sustentabilidade, uma restrição de projeto e os entregáveis do estudo preliminar.

No cartucho integrado, o recibo ganha ainda uma seção de **integração marca e espaço** (fachada, cores, grafismo, tipografia na sinalização, experiência e público) e os entregáveis dessa integração.

> Os valores de custo são referenciais para o exercício. Atualize com o CUB/SINAPI do estado.

### Alinhamento no cartucho integrado
No cartucho integrado, a arquitetura segue a marca em cadeia:
- **Programa:** o espaço da marca, definido pelo segmento do produto.
- **Referência de arquitetura:** sai de uma lista ligada à referência da marca (por exemplo, Tropicália → Escola carioca, arquitetura bioclimática tropical ou paisagismo modernista; Wabi-sabi → arquitetura japonesa tradicional ou de terra).
- **Materialidade:** combina com a referência de arquitetura; o **sistema construtivo** combina com a materialidade.
- **Cliente:** é sempre um dono de negócio compatível com o arquétipo e o público da marca (marcas de arquétipo Governante ou Amante, ou de público de alta renda, recebem padrão médio ou alto; as de arquétipo simples, padrão econômico ou médio).
- **Paleta:** é a mesma da marca.

Se você travar um módulo de arquitetura, o lado da marca e os outros módulos se adaptam a ele. Se a trava deixar algum módulo fora do tema, a tela e o recibo avisam. O recibo traz uma seção **Alinhamento de temas** que explica cada ligação. As tabelas ficam em `REF_LINK`, `MAT_LINK`, `SIS_LINK` e `CLI_MARCA`.

### Controles
- **Travar** mantém o item nos próximos sorteios (a luz "TRAVA" acende). **Girar** sorteia de novo só aquele item. No cartucho integrado, o módulo Programa fica **vinculado** ao produto.
- **Imprimir briefing** faz o recibo sair pela fenda da máquina. Nele ficam os botões **Imprimir / PDF** (folha A4), **Copiar texto** e **Copiar link**. O link reabre exatamente a mesma combinação.
- **Remover sorteados ao imprimir**: com a chave ligada, os itens que já saíram num briefing impresso não voltam ao sorteio.
- **Arquivo** guarda os briefings impressos neste navegador.

Para ampliar os bancos, edite as listas no início do script. Para marca: `PRODUTOS`, `NOMES`, `GRAFISMOS` e `REFERENCIAS`. Para arquitetura: `AREAS`, `TIPOLOGIAS`, `CLIENTES`, `SISTEMAS`, `MATERIALIDADES`, `REF_ARQ` e `INT_TIPO`. As fontes ficam em `FONTS_RAW` e as regras das paletas em `ESQUEMAS`, `PERFIS` e `genPalette`.

---

## Diagnóstico de Marca

Ferramenta do **Ferrabisk Estúdio** para diagnóstico e criação de marcas. Um único arquivo HTML, autônomo, que abre em qualquer navegador — sem instalação e sem servidor obrigatório.

**Arquivo principal:** `diagnostico-marca-ambiente-unificado.html`

Ele reúne **dois diagnósticos** numa tela inicial de escolha:

1. **Marca consolidada** — para quem já tem uma marca. Diagnóstico completo de identidade, ambiente físico e comunicação visual. Funciona **offline**; IA opcional.
2. **Marca nova** — para quem quer criar uma marca do zero e não sabe por onde começar. A **IA** analisa o nicho e sugere direção, paletas, tipografias e estilo.

---

## Arquivos do pacote

| Arquivo | Para quê |
|--------|----------|
| `diagnostico-marca-ambiente-unificado.html` | A ferramenta. É o único arquivo que os usuários abrem. |
| `proxy-cloudflare-worker.js` | Backend opcional (Cloudflare) para usar IA **sem chave por usuário**. |
| `proxy-node-server.js` | Mesmo backend, alternativa em Node.js/Express. |
| `README.md` | Este guia. |

---

## Como usar

1. Baixe o `diagnostico-marca-ambiente-unificado.html`.
2. Dê dois cliques para abrir no navegador (Chrome, Edge, Firefox, Safari).
3. Na tela inicial, escolha **"Já tenho uma marca"** ou **"Quero criar uma marca"**.

Dá para voltar à tela inicial a qualquer momento pelos botões **Início / Novo diagnóstico**. As respostas ficam salvas no navegador, então fechar e voltar não perde o preenchimento.

---

## Modo 1 — Marca consolidada

Formulário em 6 etapas: Identidade, Cores, Essência, Futuro, Ambiente e Comunicação visual. Campos obrigatórios: **nome**, **segmento** e **cores principais**.

Gera um documento com:

- **Resumo** da marca e do estado atual.
- **Análise aprofundada** (identidade, cultura, ambiente/gargalos, comunicação, futuro).
- **Insights de melhoria** priorizados (alta / média / baixa).
- **3 paletas** calculadas por teoria das cores a partir das cores informadas (refinamento análogo, contraste complementar e neutra arquitetônica).

Funciona **100% offline**. Se houver IA integrada (ver abaixo), o texto da análise é **enriquecido automaticamente**; as paletas continuam calculadas localmente.

---

## Modo 2 — Marca nova (do zero)

Formulário curto em 3 etapas: Negócio/nicho, Público/posicionamento e Personalidade/preferências de cor. Campos obrigatórios: **nicho**, **oferta**, **público** e **personalidade**.

Este modo usa **IA** e gera:

- **Direção de marca** — conceito norteador e posicionamento para o nicho.
- **Paletas de cor** sugeridas para o ramo (com HEX, nome e uso; respeita cores que a pessoa gosta/quer evitar).
- **Tipografias sugeridas** — com **prévia ao vivo**: a ferramenta carrega as fontes do Google Fonts e mostra o nome do negócio em cada uma, com link e justificativa.
- **Estilo visual** — palavras-chave de mood e direção de formas, imagens e materiais.
- **Próximos passos** — de 3 a 5 ações práticas.

> Em qualquer paleta, **clique numa amostra para copiar o HEX**.

---

## Inteligência artificial: 3 formas de usar

> **Importante:** a IA sempre precisa de **uma** chave em algum lugar. O que dá para eliminar é a chave **por usuário**.

A configuração fica no topo do HTML, no objeto `AI_CONFIG`:

```js
var AI_CONFIG = {
  proxyUrl: "",           // Opção A: URL do backend publicado
  embeddedProvider: "",   // Opção B: "anthropic" ou "openai"
  embeddedKey: "",        // Opção B: sua chave de API
  embeddedModel: "",      // opcional: ex. "claude-sonnet-4-6" ou "gpt-4o-mini"
  autoEnrich: true        // consolidada: enriquecer com IA quando houver IA integrada
};
```

Prioridade de uso: **proxy → chave embutida → chave manual do usuário**.

### Sem configurar nada (padrão)
A ferramenta pede a chave manualmente, num painel **"Modo IA"** na última etapa. Cada usuário cola a própria chave. Bom para testar antes de publicar o backend.

### Opção A — Proxy (recomendada, segura)
Você publica o backend uma vez; a chave fica **no servidor** e **ninguém a vê**. Cole a URL do backend em `proxyUrl`. A partir daí, todos usam a IA **sem digitar chave** — a última etapa mostra apenas *"IA integrada ativa"*.

### Opção B — Chave embutida (rápida, menos segura)
Preencha `embeddedProvider` e `embeddedKey` no próprio arquivo. Funciona na hora, mas **quem tiver o arquivo consegue ver a chave** — use só para distribuição interna/confiável.

---

## Publicando o proxy (Opção A)

### Cloudflare Worker (grátis, ~5 min) — `proxy-cloudflare-worker.js`
1. Acesse o painel da Cloudflare → **Workers & Pages → Create → Worker**.
2. Cole o conteúdo do arquivo e faça o **Deploy**.
3. Em **Settings → Variables and Secrets**, adicione:
   - `AI_PROVIDER` = `anthropic` (ou `openai`)
   - `AI_API_KEY` = sua chave secreta
   - `AI_MODEL` = `claude-sonnet-4-6` (ou `gpt-4o-mini`) — opcional
   - `ALLOW_ORIGIN` = `*` (ou o domínio onde o HTML será aberto)
4. Copie a URL do Worker e cole em `AI_CONFIG.proxyUrl` no HTML.

### Node.js / Express (alternativa) — `proxy-node-server.js`
Instale (`npm install express cors`), defina as variáveis de ambiente (`AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`, `ALLOW_ORIGIN`, `PORT`) e rode com `node server.js`. Publique num host (Render, Railway, Fly.io, VPS…) e use a URL pública em `proxyUrl`.

**Contrato do backend:** o HTML envia `POST { prompt, max_tokens }` e recebe `{ text }`. Para trocar de provedor, basta mudar as variáveis no servidor — não é preciso mexer no HTML.

### Segurança da chave
- **Proxy:** a chave nunca chega ao navegador. É a forma correta para uso aberto/escala.
- **Chave embutida ou manual no navegador:** prática para uso interno, mas a chave fica exposta a quem tiver o arquivo. Não use em computadores compartilhados nem distribua o arquivo com a chave salva.

---

## Personalização

Tudo que costuma mudar fica no topo do arquivo (abra com um editor de texto/código).

### Cores do estúdio — objeto `THEME`
```js
var THEME = {
  bg:        "#4c5a3e", // FUNDO da página — verde musgo
  panel:     "#5e6f4d", // caixas de seção
  panelDark: "#3d4832", // barra de etapas
  textLight: "#f4eee3", // marfim — escritos claros
  textWarm:  "#e4d2b4", // areia — textos de apoio
  inputBg:   "#f4eee3", // marfim — caixas de resposta
  inputText: "#332420", // marrom café — texto digitado
  accent:    "#b5562f", // terracota — botões e destaques
  accent2:   "#6e2a33", // bordô — cor secundária
  cafe:      "#332420"  // marrom café
};
```
Para trocar o fundo, mude `bg` (ex.: `"#6e2a33"` bordô ou `"#b5562f"` terracota). Os tons de apoio são recalculados automaticamente.

### Logo
A logo está embutida em base64 (sem dependência externa). Para trocá-la, substitua o valor de `LOGO_SRC` por um novo data URI `data:image/png;base64,...`.

### Textos e perguntas
As perguntas ficam nos arrays `STEPS` (marca consolidada) e `STEPS_NOVA` (marca nova). O título do cabeçalho está na função `header`.

---

## Privacidade e dados

- As respostas são salvas **apenas no navegador** (armazenamento local), separadas por modo.
- No modo offline, nada é enviado para fora.
- Quando a IA é usada, apenas o conteúdo das respostas é enviado ao provedor/proxy, e só no momento de gerar.
- Os botões **Início / Novo diagnóstico** limpam o resultado atual.

---

## Impressão / PDF

O botão **Imprimir / Salvar PDF** abre a caixa de impressão do navegador (escolha "Salvar como PDF"). O documento é formatado automaticamente em **fundo claro com texto escuro** — o tema escuro é só da tela —, ficando limpo para entregar ao cliente. Botões de interface não aparecem na impressão.

---

## Notas técnicas

- Arquivo único, sem build e sem dependências instaláveis.
- Fontes (Archivo, Inter, IBM Plex Mono) vêm do Google Fonts; **offline, o navegador usa fontes do sistema** sem quebrar o layout.
- A prévia de tipografia da marca nova carrega fontes do Google Fonts em tempo real (requer internet).
- Chamadas de IA usam `fetch`. Sem proxy, algumas redes podem bloquear a chamada direta ao provedor por CORS — nesse caso, a marca consolidada cai para o modo local e a marca nova exibe o erro para você corrigir. O proxy resolve isso, pois trata CORS no servidor.
