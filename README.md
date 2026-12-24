<div align="center">

<img src="docs/img/banner-ctrl3.png" alt="Gario ERP — uma plataforma CTRL+3" width="100%" />

# Gario ERP

### Venda, estoque e caixa falando a mesma língua.

ERP **multiempresa**, **modular** e **multissegmento** para alimentação, autopeças, varejo e mercado, depósito e material de construção, serviços e qualquer negócio que venda produtos ou serviços — desenvolvido pela **CTRL+3**.

> 🚧 **Em desenvolvimento** — o Gario ERP ainda está em desenvolvimento e homologação, sem lançamento comercial. Contato: contato@ctrl3.com.br

[![Acessar o Gario](https://img.shields.io/badge/▶%20conhecer%20o%20Gario-garioerp.ctrl3.com.br-101820?style=for-the-badge&labelColor=00D6C9)](https://garioerp.ctrl3.com.br)
[![Pedir proposta](https://img.shields.io/badge/pedir%20proposta-contato%40ctrl3.com.br-00D6C9?style=for-the-badge&labelColor=101820)](mailto:contato@ctrl3.com.br?subject=Quero%20uma%20proposta%20do%20Gario%20ERP)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-falar%20com%20a%20CTRL%2B3-101820?style=for-the-badge&labelColor=00D6C9)](https://wa.me/552129410844?text=Ol%C3%A1!%20Quero%20conhecer%20o%20Gario%20ERP.)

![React](https://img.shields.io/badge/React-19-101820?logo=react&logoColor=00D6C9)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-101820?logo=typescript&logoColor=00D6C9)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-101820?logo=postgresql&logoColor=00D6C9)
![Supabase](https://img.shields.io/badge/Supabase-Backend-101820?logo=supabase&logoColor=00D6C9)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages-101820?logo=cloudflare&logoColor=00D6C9)

<img src="docs/img/landing-ctrl3.png" alt="Página inicial do Gario ERP com a identidade CTRL+3" width="100%" />

</div>

> **Documentação pública do produto.** Este repositório reúne apresentação, guias, arquitetura em nível técnico e imagens do sistema. O código-fonte e as configurações privadas de produção não fazem parte deste repositório. As capturas são da versão atual no ar, com dados de demonstração fictícios.

---

## Por que o Gario?

Pequeno negócio não precisa de um sistema feito para indústria grande — precisa que **a venda registrada uma vez atualize tudo**: estoque pela ficha técnica, financeiro com a taxa e o prazo da maquininha, painel, DRE e auditoria. É isso que o Gario faz, com a linguagem e o menu do seu segmento.

- **Menos cliques no balcão:** busca rápida de produtos e peças, PDV direto e orçamento que vira pedido sem redigitar.
- **Controle de verdade:** quem pode dar desconto, quem alterou o quê e quando — auditoria com antes/depois em todas as tabelas.
- **Preço sob controle:** formação de preço por custo, frete, impostos e margem; tabelas comerciais com validade e faixa por quantidade.
- **Estoque que fecha:** saldo, reservado, comprado, disponível e previsto, com depósitos endereçados (WMS) e conferência na entrada e na saída.
- **Fiscal preparado:** NF-e, NFC-e e NFS-e com validações contra rejeições comuns, fila de emissão e numeração sem buracos (ativação por empresa, com certificado e homologação).
- **Cresce com você:** módulos por segmento e por plano, várias empresas e filiais no mesmo ambiente, acesso pelo celular como aplicativo (PWA) e teste acompanhado, sem instalar nada.

## Fluxos que trabalham por você

| Fluxo | Como funciona |
| --- | --- |
| **Orçamento → pedido → faturamento** | Orçamento vira pré-pedido e pedido de venda sem redigitar; preço vem da tabela, desconto tem limite por papel e o estoque fica reservado. PDF A4 e envio por WhatsApp com mensagem pronta. Faturamento em abas: ordem de entrega, NFC-e, NF-e e NFS-e numa tela só. |
| **Venda no PDV** | Busca, adicionais, tabela de preço, formas de pagamento com taxa e prazo, parcelamento por bandeira, crédito do cliente, devolução e troca com vale-troca, impressão 80 mm. |
| **Caixa sob controle** | Quem abre e fecha, limite de sangria, **fechamento cego** e diferença justificada; no restaurante, mapa de mesas e comandas. |
| **Compra → conferência cega → estoque** | Pedido de compra total, parcial ou com corte; recebimento com **conferência cega** (quem confere não vê a quantidade esperada), divergências registradas, nota de entrada pelo XML e entrada no depósito endereçado. |
| **WMS e depósitos** | Endereçamento rua-prédio-nível, transferências entre depósitos, filiais e empresas, inventário por contagem e movimentações rastreadas — estoque só muda por movimentação. |
| **Entrega** | Ordem de entrega a partir da venda ou do pedido, romaneio com assinatura, etapas (carregando, em rota, entregue), valor a cobrar na rua e link do mapa. |
| **Financeiro** | Contas a pagar e receber com valor líquido, baixas, fluxo de caixa e **DRE** com análise vertical, comparação, ponto de equilíbrio e últimos 6 meses. Meta do mês com projeção e alertas do que precisa de atenção. |
| **Cotação com fornecedores** | Cotação enviada por portal público e e-mail em nome da sua empresa, com revisão antes do envio e comparação das respostas. |
| **Fiscal** | Emitente com consulta de CNPJ, classificação NCM/CEST/CFOP/CST-CSOSN, rascunho validado, fila, cancelamento e adaptador de emissão. |
| **Cobrança e crédito** | Venda a prazo com limite por cliente, recebimento parcial, cobrança pronta no WhatsApp, histórico de crédito, autorização de superior, faturamento agrupado e fila de negativação (SPC/Serasa) com exportação. |
| **Garantias** | Controle de garantias separado do ERP e integrado à plataforma, com garantia aberta pela venda e prazo conferido: veja o [Gario Garantias](https://github.com/allancorreaz/Gario-garantias). |

## Módulos por segmento

O mesmo núcleo, com vocabulário, menu e identidade de cada segmento — cada negócio vê só o que usa:

| Segmento | O que ganha |
| --- | --- |
| **Alimentação** | Pedidos em tempo real, mesas e comandas, cardápio digital com QR Code e Pix, cozinha (KDS), ficha técnica, adicionais, WhatsApp que avisa sozinho e entregas. |
| **Autopeças, varejo e mercado** | PDV rápido, busca de peças e catálogos num lugar só para o balcão vender com menos cliques, tabelas de preço, crédito do cliente, garantias e fidelidade. |
| **Depósito e material de construção** | Orçamentos grandes sem retrabalho, depósitos e endereçamento, romaneio, entrega com valor a cobrar e cotação com fornecedores. |
| **Serviços** | Atendimentos, orçamentos, clientes, financeiro e fiscal aplicáveis à operação. |
| **Outro negócio** | Comercial, estoque, financeiro e gestão com os módulos que a sua operação usa — nada de tela que não serve. |

## Telas

| Página inicial (identidade CTRL+3) | Acesso |
| --- | --- |
| <img src="docs/img/landing-ctrl3.png" alt="Página inicial do Gario ERP" /> | <img src="docs/img/login-ctrl3.png" alt="Tela de acesso do Gario ERP" /> |

Capturas reais da versão atual em [garioerp.ctrl3.com.br](https://garioerp.ctrl3.com.br), com dados de demonstração fictícios.

## Diferenciais

- **Regras no banco, não na tela.** Preço, estoque, financeiro, transições de status, numeração fiscal e limites de desconto são validados no PostgreSQL (RLS + funções). Ocultar um botão nunca é o controle de segurança.
- **Multiempresa de verdade.** Isolamento por empresa, papéis por pessoa (proprietário, administrador, gerente, caixa, cozinha, atendente) e permissões por módulo.
- **Auditoria completa.** Inserções, alterações e exclusões com autor e antes/depois.
- **Planilha sem dor.** Importação de produtos, preços, custos, estoque e classificação fiscal em `.xlsx`, com erro por linha sem travar o resto — e exportação para reimportar.
- **Portabilidade.** Exportação contábil e portabilidade dos seus dados em ZIP: seus dados são seus.
- **Ajuda dentro do sistema.** Central de Ajuda por módulo e segmento, tour guiado e botão de ajuda em cada tela.
- **Identidade CTRL+3.** Visual grafite (`#101820`) e turquesa (`#00D6C9`), rápido no computador e no celular, instalável como aplicativo.

## Arquitetura e tecnologias

Monólito modular: aplicação web organizada por domínios, backend PostgreSQL com serviços gerenciados.

```mermaid
flowchart LR
  U[Usuário / Navegador] --> WEB[React SPA / PWA]
  WEB -->|Supabase client| API[Supabase APIs]
  WEB -->|RPC| DB[(PostgreSQL + RLS)]
  API --> DB
  DB --> RT[Realtime]
  EF[Edge Functions] --> DB
  EF -->|HTTPS quando configurado| EXT[Provedores externos]
  CF[Cloudflare Pages] --> WEB
```

| Camada | Tecnologias |
| --- | --- |
| Frontend | React 19, TypeScript strict, Vite |
| Interface | Tailwind CSS, componentes no padrão shadcn/ui, lucide-react |
| Estado e dados | TanStack Query, React Router, React Hook Form + Zod |
| Banco de dados | PostgreSQL (Supabase) com Row Level Security |
| Backend gerenciado | Supabase Auth, Realtime, Storage e Edge Functions |
| Hospedagem web | Cloudflare Pages |
| Testes | Vitest e PGlite (Postgres em memória, testando RLS e regras de verdade) |

Mais detalhes: [Arquitetura](docs/ARQUITETURA.md) · [Guia do sistema](docs/GUIA-DO-SISTEMA.md) · [Fiscal](docs/FISCAL.md) · [Central de Ajuda](docs/CENTRAL-DE-AJUDA.md) · [Assinaturas](docs/ASSINATURA.md) · [WhatsApp](docs/WHATSAPP.md) · [Histórico público](CHANGELOG.md)

## Fiscal, com honestidade

O módulo fiscal organiza emitente, destinatários, itens, classificação tributária e validações antes da transmissão, contemplando NF-e, NFC-e e NFS-e. A emissão em produção de cada empresa depende de certificado digital, credenciais do provedor, parâmetros tributários confirmados pelo contador e homologação — a CTRL+3 acompanha essa ativação com você.

## Planos

Planos com módulos e limites configuráveis por empresa — do negócio que está começando à operação com depósitos, fiscal e várias lojas. **Os valores não ficam nesta página**: cada proposta considera segmento, módulos e tamanho da operação, para você não pagar por tela que não usa.

## Peça uma proposta

Quer ver o Gario funcionando com a cara do seu negócio?

- **E-mail:** [contato@ctrl3.com.br](mailto:contato@ctrl3.com.br?subject=Quero%20uma%20proposta%20do%20Gario%20ERP)
- **WhatsApp:** [+55 21 2941-0844](https://wa.me/552129410844?text=Ol%C3%A1!%20Quero%20conhecer%20o%20Gario%20ERP.)
- **Site da CTRL+3:** [ctrl3.com.br](https://ctrl3.com.br)
- **Conhecer o sistema:** [garioerp.ctrl3.com.br](https://garioerp.ctrl3.com.br)
- **Módulo de garantias:** [github.com/allancorreaz/Gario-garantias](https://github.com/allancorreaz/Gario-garantias)

---

<sub>© CTRL+3 — Gario ERP. Produto proprietário. Este repositório contém documentação e materiais públicos; o código-fonte e as configurações privadas não são distribuídos aqui.</sub>
