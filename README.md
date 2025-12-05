**🧠 Landing — consultorio-odontologico**
Breve landing page para divulgação de serviços de um consultório odontológico. Projeto direcionado a profissionais de odontologia e agências digitais que precisam de uma página estática leve, acessível e otimizada para conversão (contato/telefone/agenda).

## 📸 Demonstração
- ![Landing - Consultório Odontológico](./assets/Odonto.png)

Se houver múltiplas imagens, elas serão dispostas em sequência conforme a pasta `./assets/`.

## 🎯 Objetivo do Projeto
Fornecer uma landing page estática rápida e de baixo custo que permita ao consultório captar leads, apresentar serviços, equipe e permitir contato rápido (telefone/WhatsApp/agendamento). Concebido para ser facilmente hospedado em CDN ou servidor estático (Netlify, Vercel, S3 + CloudFront) e ligado a campanhas de mídia paga.

## 🧩 Tecnologias Utilizadas
- **Linguagem principal:** HTML5
- **Estilos:** CSS3 (arquivo `style.css`)
- **Interatividade:** JavaScript vanilla (arquivo `script.js`)
- **Ativos:** imagens e GIFs em `./assets/`
- **Ferramentas de desenvolvimento:** qualquer editor de texto, browser moderno; opcionalmente `node`/`npm` para ferramentas de build (não incluídas)
- **Hospedagem recomendada:** CDN/hosting estático (Netlify, Vercel, S3)

## 🏛 Arquitetura da Aplicação
Estrutura propositalmente simples, pensada para landing pages estáticas que precisam de alto desempenho e manutenção mínima.

Organização do código e responsabilidades:
- `index.html`: marcação principal, meta tags para SEO e OpenGraph, estrutura semântica para acessibilidade.
- `style.css`: todas as regras de estilo da landing; organizado por seções (header, hero, serviços, contato, footer).
- `script.js`: comportamentos pequenos, manipulação do DOM para formulário de contato, tracking, validação leve e integração com APIs externas (ex.: Webhooks ou APIs de CRM).
- `assets/`: imagens, ícones e GIFs usados pela página.

Diagrama ASCII (visão simplificada):

```
consultorio-odontologico/
├─ index.html        # Estrutura semântica e conteúdo
├─ style.css         # Estilos principais (criticamente carregados)
├─ script.js         # Interações e integrações externas leves
└─ assets/
   └─ Odonto.png     # Imagens e screenshots
```

Fluxo geral de funcionamento:
- O browser solicita `index.html` → carrega CSS crítico → renderiza conteúdo estático → carrega `script.js` de forma assíncrona para comportamentos não-blocking → interações do usuário (ex.: clique em CTA) disparam validação e envio de dados para endpoint configurado (Webhook/CRM).

## 🧠 Decisões Técnicas Importantes
- Arquitetura estática: reduz tempo de entrega, custos e superfície de ataque. Para uma landing página isso maximiza ROI.
- HTML + CSS + JS vanilla: elimina dependências e facilita performance, debugging e compatibilidade entre hosts sem pipeline de build.
- Assets otimizados: imagens tratadas para web (WebP quando aplicável), tamanhos responsivos e lazy-loading para melhorar LCP e CLS.
- Progressive enhancement: conteúdo acessível mesmo com JS desativado; scripts adicionam conveniência (validação, tracking) sem bloquear acesso ao conteúdo.
- Integração via webhooks/REST: preferível em vez de integrações pesadas no cliente; mantém o cliente leve e a lógica de negócio no servidor/CRM.

Trade-offs:
- Não usar framework reduz produtividade em features complexas, mas para uma landing page o ganho em performance e simplicidade compensa.
- Sem backend próprio embutido: facilita deploy mas exige serviço externo para persistência (CRM/Google Sheets/API de e-mail).

## ✨ Principais Funcionalidades
- Seção hero com CTA (telefone/WhatsApp/agendamento)
- Apresentação de serviços e diferenciais
- Formulário de contato leve com validação no cliente
- Integração fácil com serviços de captura (Webhooks, Zapier, Integromat)
- Otimizações SEO básicas (meta tags, OpenGraph)

## 🔄 Fluxo de Funcionamento (detalhado)
1. Usuário acessa a URL da landing.
2. `index.html` é entregue pelo servidor estático.
3. CSS crítico é aplicado e página é renderizada rapidamente.
4. Usuário interage com CTA ou formulário.
5. `script.js` valida os dados localmente e realiza um `fetch` para endpoint configurado (ex.: webhook do CRM).
6. Servidor/external service recebe lead e processa (envio de e-mail, inserção no CRM, disparo de SMS/WhatsApp).
7. Página mostra feedback imediato ao usuário (success/failure).

Seção IA: não há integração nativa com modelos de IA neste escopo; caso se deseje, a arquitetura admite uma camada de backend que consulte APIs (ex.: para geração de conteúdo dinâmico ou chat de agendamento) sem impactar a página pública.

## 📂 Estrutura de Pastas
Tree automático (conforme o estado atual do workspace):

```
./
├─ index.html
├─ style.css
├─ script.js
└─ assets/
   └─ Odonto.png
```

Lógica por pasta/arquivo:
- `index.html`: ponto único de entrada — modularizar se necessário com `includes` no build.
- `style.css`: manter organizado por seções e usar variáveis CSS para temas e cores.
- `script.js`: manter funções pequenas e testáveis; extrair integrações em módulos quando crescer.

## 🧱 Desafios Encontrados e Soluções
1. Performance (imagens grandes): compressão com ferramentas como `imagemin` e servir formatos modernos (WebP). Resultado: LCP melhorado e menor TTFB aparente.
2. Compatibilidade de dispositivos móveis: layout mobile-first e uso de media queries e unidades relativas (rem, %) para garantir responsividade consistente.
3. Captação de leads confiável sem backend: uso de webhooks externos (Zapier/Make) para persistência e redundância, com fallback de envio por e-mail via serviço SMTP se o webhook falhar.
4. Rastreabilidade e analytics: evitar dependências pesadas colocando tracking assíncrono e amostragem quando necessário para não degradar desempenho.
5. Acessibilidade (WCAG): uso de semantic HTML, labels nos formulários, contraste adequado e foco visível para componentes interativos.

## 📈 Possíveis Melhorias Futuras
- Adicionar suíte de testes E2E (Playwright) para validar fluxo de lead e cliques em CTA.
- Introduzir um pipeline de build (Parcel/Vite) apenas se houver necessidade de componentes reutilizáveis ou templates dinâmicos.
- Modularizar CSS com metodologia (BEM/ITCSS) se o projeto crescer.
- Implementar CI que rode validações de HTML/CSS e testes de acessibilidade automatizados (axe-core).
- Cache e CDN com políticas de cache e purge para deploys rápidos.
- Implementar SSR/SSG caso o site passe a ter conteúdo dinâmico com frequente atualização (ex.: blog).

## 🔒 Segurança
Projeto estático — superfície reduzida, mas atenção a:
- Validação do lado cliente e servidor (server-side) para qualquer entrada enviada por forms.
- Escapar/sanitizar dados antes de persistir em sistemas externos.
- Usar tokens seguros/HMAC se enviar informações sensíveis para APIs; preferir backends para operações sensíveis.
- Configurar políticas de CORS e CSP no host/CDN para prevenir injeção e clickjacking.

## 📦 Instalação e Execução
Projeto é estático; estas instruções cobrem os cenários mais comuns.

1) Abrir localmente (modo rápido):

```bash
# A partir da raiz do projeto
open index.html   # abre no browser (macOS); no Windows use explorer ou abra manualmente
```

2) Servir via HTTP simples (recomendado para testar rotas relativas e fetch):

```bash
# Usando Python 3 (porta 8000)
python -m http.server 8000
# Acesse: http://localhost:8000

# Ou, se preferir node + serve
npx serve . -l 5000
# Acesse: http://localhost:5000
```

3) Deploy sugerido: subir `index.html`, `style.css`, `script.js` e `assets/` para um host estático (Netlify/Vercel/S3+CloudFront). Configurar regras de cache e HTTPS.

## 🧪 Testes
Não há suíte de testes incluída para este repositório estático por padrão.
Recomendações:
- Adicionar testes E2E com Playwright para validar journey de lead.
- Testes de performance com Lighthouse em CI (thresholds para LCP, FID, CLS).

## 📝 Licença
Projeto privado

## 👤 Autor
**Gabriel Albuquerque Scrignoli**  
GitHub: https://github.com/GabrielScrin  
LinkedIn: https://linkedin.com/in/gabrielscrignoli

---

Link do projeto (principal): http://digitaleducacao.com.br/consultorio-odontologico
