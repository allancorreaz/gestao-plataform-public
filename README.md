<div align="center">

<img src="docs/img/logo.svg" width="80" alt="Gario ERP" />

# Gario ERP

### Gestão integrada para pequenos negócios.

ERP SaaS **multiempresa**, **modular** e **multissegmento** para alimentação, varejo, materiais de construção, prestadores de serviço e comércio em geral. Um núcleo compartilhado adapta menus, termos e identidade visual ao segmento de cada empresa.

[![Acessar o Gario](https://img.shields.io/badge/▶%20acessar%20o%20Gario-gestao--plataform.pages.dev-0E3B2E?style=for-the-badge)](https://gestao-plataform.pages.dev)
[![CTRL+3](https://img.shields.io/badge/desenvolvido%20por-CTRL%2B3-111827?style=for-the-badge)](https://ctrl3.com.br)

![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-4169e1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3ecf8e?logo=supabase&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages-f38020?logo=cloudflare&logoColor=white)

<img src="docs/img/painel.png" alt="Painel do Gario ERP" width="100%" />

</div>

> **Documentação pública do produto.** Este repositório reúne apresentação, guias, arquitetura em nível técnico e imagens demonstrativas. O código-fonte e as configurações privadas de produção não fazem parte deste repositório.

---

## Sumário

- [Sobre o Gario](#sobre-o-gario)
- [O que o sistema oferece](#o-que-o-sistema-oferece)
- [Segmentos atendidos](#segmentos-atendidos)
- [Experiência e telas](#experiência-e-telas)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Multiempresa e segurança](#multiempresa-e-segurança)
- [Módulos](#módulos)
- [Integrações](#integrações)
- [Fiscal](#fiscal)
- [Central de Ajuda](#central-de-ajuda)
- [Planos e licenciamento](#planos-e-licenciamento)
- [Documentação técnica](#documentação-técnica)
- [CTRL+3 e contato](#ctrl3-e-contato)

---

## Sobre o Gario

O Gario ERP foi concebido para organizar a operação de pequenos negócios sem impor a complexidade de sistemas voltados a grandes indústrias. Reúne vendas, estoque, compras, financeiro, gestão comercial, atendimento e rotinas administrativas em uma plataforma web.

A proposta é reduzir retrabalho: uma operação registrada no sistema alimenta os módulos relacionados. A conclusão de uma venda, por exemplo, pode refletir no estoque, no financeiro, nos indicadores e na auditoria conforme as regras configuradas para a empresa.

O produto utiliza uma arquitetura única com módulos e experiências ajustados ao contexto de cada segmento.

## O que o sistema oferece

| Área | Recursos |
| --- | --- |
| **Vendas e PDV** | Registro de vendas, pedidos, adicionais, tabelas de preço, formas de pagamento, caixa e impressão de comprovantes. |
| **Comercial** | Orçamentos, pré-pedidos, pedidos de venda, negociação controlada por permissões, documentos em PDF e reserva de estoque. |
| **Estoque e compras** | Produtos, ficha técnica, custo médio, compras, saldos, depósitos, endereçamento, inventário e transferências. |
| **Preços** | Composição de custos, cálculo por markup ou margem desejada, tabelas comerciais e atualização de preços. |
| **Financeiro** | Contas a pagar e receber, baixas, fluxo de caixa, taxas de pagamento e demonstrativo de resultado (DRE). |
| **Entregas** | Ordens de entrega, romaneios, etapas operacionais, responsável e informações para acompanhamento. |
| **Fiscal** | Cadastro fiscal, classificação de produtos/serviços, validações e preparação de documentos NF-e, NFC-e e NFS-e. A emissão em produção depende da ativação e configuração do provedor para cada operação. |
| **Cadastros** | Clientes, fornecedores, produtos, serviços, equipe e dados da empresa. |
| **Gestão e controle** | Painéis, relatórios, auditoria, perfis de acesso, regras operacionais e licenciamento. |
| **Experiência** | Interface responsiva, PWA instalável, temas por empresa, tours guiados e Central de Ajuda. |

## Segmentos atendidos

O Gario compartilha o mesmo núcleo de negócio e adapta vocabulário, navegação e recursos apresentados:

| Segmento | Exemplos de uso |
| --- | --- |
| **Alimentação** | Pedidos, mesas, cardápio digital, cozinha, ficha técnica e entregas. |
| **Varejo** | PDV, produtos, clientes, estoque, tabelas de preço e pagamentos. |
| **Material de construção** | Orçamentos, pedidos de venda, depósitos, endereçamento e entregas. |
| **Serviços** | Atendimentos, clientes, orçamentos e rotinas financeiras/fiscais aplicáveis. |
| **Comércio em geral** | Operação comercial e administrativa com módulos conforme a necessidade. |

## Experiência e telas

| Painel | Produtos e estoque |
| --- | --- |
| <img src="docs/img/painel.png" alt="Painel" /> | <img src="docs/img/produtos.png" alt="Produtos" /> |
| **Formação de preço** | **Orçamento** |
| <img src="docs/img/precos.png" alt="Formação de preço" /> | <img src="docs/img/orcamento.png" alt="Orçamento" /> |

<p align="center"><img src="docs/img/cardapio.png" alt="Cardápio digital" width="300" /></p>

As imagens demonstrativas utilizam dados fictícios. Não representam dados de clientes ou ambientes reais.

## Arquitetura

O Gario é implementado como um **monólito modular**: uma aplicação web organizada por domínios funcionais, com backend PostgreSQL e serviços gerenciados. Essa abordagem mantém a operação e a implantação simples sem misturar as responsabilidades internas dos módulos.

```mermaid
flowchart LR
  U[Usuário / Navegador] --> WEB[React SPA / PWA]
  WEB -->|Supabase client| API[Supabase APIs]
  WEB -->|RPC| DB[(PostgreSQL)]
  API --> DB
  DB --> RLS[Políticas RLS]
  DB --> RT[Realtime]
  WEB --> ST[Supabase Storage]
  EF[Edge Functions] --> DB
  EF -->|HTTPS quando configurado| EXT[Provedores externos]
  GH[GitHub Actions] -->|validação e migrations| DB
  GH -->|build e publicação| CF[Cloudflare Pages]
  CF --> WEB
```

### Organização por camadas

- **Interface:** React, rotas, componentes, formulários e experiência responsiva.
- **Domínios:** módulos separados por responsabilidade, como vendas, produtos, estoque, financeiro, fiscal e administração.
- **Serviços de aplicação:** camada de acesso aos dados e integração com os serviços do backend.
- **Banco de dados:** PostgreSQL, migrations versionadas, funções SQL e políticas de segurança.
- **Funções server-side:** Supabase Edge Functions para operações que precisam de execução no servidor e comunicação com provedores.
- **Entrega:** pipeline de validação e build; frontend distribuído pelo Cloudflare Pages.

Mais detalhes: [Arquitetura do sistema](docs/ARQUITETURA.md).

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 8 |
| Interface | Tailwind CSS v4, componentes no padrão shadcn/ui e lucide-react |
| Estado e dados | TanStack Query, React Router |
| Formulários e validação | React Hook Form e Zod |
| Banco de dados | PostgreSQL gerenciado pelo Supabase |
| Segurança de dados | Row Level Security (RLS), funções SQL e triggers |
| Backend gerenciado | Supabase Auth, Realtime, Storage e Edge Functions |
| Hospedagem web | Cloudflare Pages |
| CI/CD | GitHub Actions |
| Testes | Vitest e PGlite; Playwright para automação de navegador e capturas |

## Multiempresa e segurança

O sistema foi estruturado para atender várias empresas com separação lógica dos dados.

- **Isolamento por empresa:** políticas RLS controlam o acesso aos registros vinculados a cada empresa.
- **Vínculo e permissões:** usuários podem participar de empresas com perfis e permissões diferentes.
- **Autorização no backend:** regras importantes são verificadas no banco; ocultar um botão na interface não é considerado controle de segurança suficiente.
- **Integridade operacional:** funções e triggers protegem transições, saldos e relacionamentos entre registros.
- **Auditoria:** operações relevantes registram autoria e histórico de alterações.
- **Credenciais:** segredos de provedores devem permanecer no ambiente server-side; não são publicados neste repositório.

A segurança efetiva depende da manutenção das políticas, funções, permissões e configurações do ambiente de produção.

## Módulos

Os módulos são organizados por domínio e podem ser disponibilizados conforme o plano e as permissões da empresa:

- Painel e indicadores
- Vendas, PDV e pedidos
- Cozinha e cardápio digital
- Produtos, serviços e clientes
- Preços e tabelas comerciais
- Estoque, compras, depósitos e inventário
- Orçamentos, pedidos de venda e entregas
- Financeiro, fluxo de caixa e DRE
- Fiscal
- Equipe, perfis, configurações e auditoria
- Administração da plataforma
- Central de Ajuda

A disponibilidade pode variar de acordo com o plano contratado, a configuração da empresa e o segmento.

## Integrações

O produto utiliza integrações externas para complementar serviços específicos. A disponibilidade depende da configuração e das credenciais válidas no ambiente de cada implantação.

| Serviço / tecnologia | Finalidade |
| --- | --- |
| **Supabase** | Banco de dados, autenticação, armazenamento, funções e atualizações em tempo real. |
| **Cloudflare Pages** | Hospedagem e distribuição do frontend. |
| **Asaas** | Integração de cobrança e assinatura da plataforma, quando habilitada. |
| **Focus NFe** | Adaptador previsto para comunicação de emissão fiscal. A ativação em produção exige configuração e homologação. |
| **ViaCEP** | Consulta de endereços por CEP. |
| **BrasilAPI** | Consulta de dados cadastrais de CNPJ. |
| **GitHub Actions** | Automação de validações e rotinas de entrega. |

## Fiscal

O módulo fiscal organiza dados do emitente, destinatários, itens, classificação tributária e validações antes da transmissão. O escopo contempla NF-e, NFC-e e NFS-e.

**Importante:** possuir telas, estrutura de dados e validações fiscais não significa que a emissão esteja automaticamente habilitada para qualquer empresa. A operação real depende de certificado digital, credenciais, parâmetros tributários, provedor, ambiente de homologação e autorização dos órgãos competentes. A classificação fiscal deve ser confirmada pelo responsável contábil/fiscal da empresa.

Consulte [Documentação fiscal](docs/FISCAL.md).

## Central de Ajuda

A Central de Ajuda é integrada ao frontend e disponibiliza conteúdo público por módulos, artigos, segmentos e catálogo de erros. O conteúdo é versionado junto ao código e publicado como parte do frontend; não depende de um CMS separado.

Detalhes técnicos: [Arquitetura da Central de Ajuda](docs/CENTRAL-DE-AJUDA.md).

## Planos e licenciamento

O Gario possui planos com limites e módulos configuráveis. A plataforma aplica regras de licença e permissões no backend, e não apenas na apresentação do menu. Os módulos e limites comerciais podem ser ajustados pela administração da plataforma.

Para valores, condições e disponibilidade atualizados, consulte o canal comercial oficial.

## Documentação técnica

| Documento | Conteúdo |
| --- | --- |
| [Guia do sistema](docs/GUIA-DO-SISTEMA.md) | Orientações de uso dos módulos e processos. |
| [Arquitetura](docs/ARQUITETURA.md) | Componentes, camadas, tenancy, segurança e dados. |
| [Central de Ajuda](docs/CENTRAL-DE-AJUDA.md) | Implementação, conteúdo, busca, publicação e manutenção da ajuda. |
| [Fiscal](docs/FISCAL.md) | Escopo, validações e pré-requisitos de emissão. |
| [Assinaturas](docs/ASSINATURA.md) | Conceitos do ciclo de cobrança e licenciamento. |
| [WhatsApp](docs/WHATSAPP.md) | Recursos e limites da integração de mensagens. |
| [Histórico público](CHANGELOG.md) | Marcos e atualizações relevantes do produto. |

## CTRL+3 e contato

O Gario ERP é desenvolvido pela **CTRL+3**.

- Site: [ctrl3.com.br](https://ctrl3.com.br)
- E-mail: [contato@ctrl3.com.br](mailto:contato@ctrl3.com.br)
- WhatsApp: [+55 21 2941-0844](https://wa.me/552129410844)
- GitHub: [allancorreaz](https://github.com/allancorreaz)

---

<sub>© CTRL+3 — Gario ERP. Produto proprietário. Este repositório contém documentação e materiais públicos; o código-fonte e as configurações privadas não são distribuídos aqui.</sub>
