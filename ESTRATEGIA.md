# LP Direito de Família — Fernanda Laiber Fachette

Solicitante: Jeferson (Alcateia) · Webdesigner: Paulo Jr · Prazo WAR: 15/12/2026
Página: `index.html` (HTML estático, sem dependências além do Google Fonts). Feita com a skill `lp-scale`, família "editorial com foto".

## 1. Estratégia

- **H1:** "Entenda seus direitos antes de decidir." Retoma o "Entenda Seus Direitos" do anúncio e o eixo preventivo do briefing (orientar antes que vire processo).
- **Promessa:** orientação em divórcio, guarda, união estável e inventário, com a própria Fernanda conduzindo o caso, on-line para todo o Brasil e presencial em Cariacica/ES.
- **Conversão:** só WhatsApp, CTA "Conversar com a advogada" em todos os botões. Os cards de área abrem o WhatsApp com a mensagem do tema.
- **Conceito visual:** padrão editorial das referências (Ingridi): foto de fundo no card do hero com degradê lateral, aba de credenciais no canto, foto em card com legenda em vidro no sobre e foto ocupando a coluna direita do CTA final. Paleta azul-marinho #0D2A4A + dourado #E9C567 + azuis claros do logo (assinatura), Playfair Display + Plus Jakarta Sans.

## 2. Estrutura

| # | Seção | Função |
|---|---|---|
| 0 | Barra no hero (logo, menu, CTA) | CTA sempre à mão no desktop |
| 1 | Hero | H1, áreas, CTA, foto de fundo, aba de credenciais (Atuação · OAB · Atendimento) |
| 2 | Faixa rolante | As 4 áreas + partilha + atendimento on-line |
| 3 | Áreas de atuação | 4 cards com ícone, cada um com link de WhatsApp do tema |
| 4 | Antes de agir, entenda cada ponto | O "o que acontece se não resolver" do briefing, em tom informativo |
| 5 | Como funciona | 5 etapas do pós-conversão do briefing |
| 6 | Atendimento on-line | Responde a objeção "ela é de outro estado" |
| 7 | Sobre | Atendimento pessoal pela própria Fernanda + credenciais |
| 8 | Avaliações | 5,0 · 89 avaliações, com link para o Google |
| 9 | FAQ | As 6 objeções do briefing + "preciso ir ao escritório?" |
| 10 | CTA final | Card marinho centralizado com a assinatura do logo em marca d'água |
| 11 | Rodapé | Razão social, OAB, áreas, atendimento, nota legal |

## 3. Tracking

- GTM `GTM-5M7DXJNV` com o snippet oficial (head + noscript). O código colado no WAR era um gtag/gtm.js mal formado e não foi usado.
- Número e mensagens do WhatsApp ficam em `WA_NUM` / `WA_MSG` no script, no fim do arquivo.
- Cada clique envia `dataLayer.push({event:'clique_whatsapp', cta_posicao:…})`. Posições: `header`, `hero`, `card-divorcio`, `card-guarda`, `card-uniao-estavel`, `card-inventario`, `antes`, `como-funciona`, `sobre`, `faq`, `final`, `flutuante`.
- **Falta no GTM:** acionador de evento personalizado `clique_whatsapp` e a tag de conversão do Google Ads (o briefing pede a conversão no clique).

## 4. Pendências (antes de publicar)

1. **Número da OAB/ES** — tirado da página até chegar (pedido do Paulo). Quando vier, recolocar em: aba de credenciais do hero ("Registro"), credenciais e legenda da foto no Sobre, e as duas linhas do rodapé. Obrigatório pelo Código de Ética antes de publicar.
2. ~~Fotos~~ — feito. Seguindo o pedido do Jeferson (identidade azul + dourado do logo, foto de vermelho; se forem 2, a de vermelho e a de bege):
   - `hero-desktop.webp` / `hero-mobile.webp` / `og.jpg` — IMG_4309 (vermelho)
   - `sobre.webp` — IMG_4269 (terno bege)
   - `logo-dourado.png` (topo, CTA final) e `logo-marinho.png` (rodapé), recortados das artes do logo
   - `favicon.png` / `apple-touch-icon.png` — o "F" da assinatura sobre o marinho
   - `areas/*.jpg` — fotos de banco Freepik baixadas pelo Magnific (licença do plano da Scale), 900×1200:
     divórcio #9597809, guarda #26690808, união estável #40954412, inventário #29794290
   Originais em `material/` (fora do git).
3. **Avaliações** — o briefing cita 87 em um campo e 89 em outro. Usei 89 (o campo que traz o link). Conferir no Google antes de publicar.
4. **Domínio e hospedagem** — o briefing diz que a cliente não tem. Publicar na Vercel da Scale até definir.
5. `image.png` na raiz da pasta não é material da cliente (é print de outro sistema). Está no `.gitignore`; pode apagar.

## 5. Conformidade com a OAB

- Sem "especialista" (o briefing confirma que o título não existe): usado "atuação em".
- Sem preço: a FAQ diz que os honorários são explicados no atendimento.
- Sem promessa de prazo ou resultado; o bloco "antes de agir" é informativo, sem apelo ao medo (pedido expresso do briefing).
- Sigilo reforçado (objeção de exposição).
- **Para a advogada validar:** a exibição da nota e da quantidade de avaliações do Google (pedida no briefing) é zona cinzenta no Provimento 205/2021.
