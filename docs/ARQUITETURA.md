# Arquitetura do Gario ERP

## 1. Visão geral

O Gario ERP é um SaaS de gestão **multiempresa**, **modular** e **multissegmento**. Um único núcleo de aplicação atende empresas de alimentação, varejo, materiais de construção, serviços e comércio em geral. O contexto de cada empresa determina os módulos disponíveis e a experiência apresentada, incluindo vocabulário, navegação e identidade visual.

A arquitetura atual é um **monólito modular**: um frontend React organizado por domínios, integrado a um backend gerenciado baseado em PostgreSQL e serviços Supabase. Não há necessidade de distribuir os módulos em microsserviços independentes para atender ao escopo atual.

## 2. Visão lógica

```mermaid
flowchart TB
  subgraph Client["Cliente"]
    UI["React SPA / PWA"]
    ROUTER["React Router"]
    MODULES["Módulos por domínio"]
    UI --> ROUTER --> MODULES
  end
  subgraph Backend["Backend gerenciado"]
    AUTH["Supabase Auth"]
    API["PostgREST / RPC"]
    DB[("PostgreSQL")]
    RLS["Row Level Security"]
    REALTIME["Supabase Realtime"]
    STORAGE["Supabase Storage"]
    EDGE["Supabase Edge Functions"]
    API --> DB
    DB --- RLS
    DB --- REALTIME
    EDGE --> DB
  end
  MODULES --> API
  UI --> AUTH
  MODULES --> STORAGE
  EDGE --> EXT["Provedores externos configurados"]
  CI["GitHub Actions"] --> DB
  CI --> HOST["Cloudflare Pages"]
  HOST --> UI
```

O diagrama representa responsabilidades lógicas. A disponibilidade de cada integração externa depende da configuração do ambiente.

## 3. Stack tecnológica

| Camada | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Interface | React 19 + TypeScript | Aplicação web tipada e componentizada |
| Build | Vite 8 | Desenvolvimento e geração do bundle |
| Rotas | React Router | Navegação e proteção de áreas internas |
| UI | Tailwind CSS v4, Radix/shadcn patterns, lucide-react | Componentes, acessibilidade e identidade visual |
| Estado remoto | TanStack Query | Cache, sincronização e revalidação |
| Formulários | React Hook Form + Zod | Estado e validação de entradas |
| Banco | PostgreSQL / Supabase | Persistência, integridade e regras de negócio |
| Autenticação | Supabase Auth | Identidade e sessão |
| API de dados | PostgREST e RPC | Acesso a dados e operações transacionais |
| Realtime | Supabase Realtime | Atualizações em tempo real onde aplicável |
| Arquivos | Supabase Storage | Armazenamento de arquivos e imagens |
| Execução server-side | Supabase Edge Functions (Deno) | Integrações e operações privilegiadas |
| Hospedagem | Cloudflare Pages | Distribuição do frontend |
| CI | GitHub Actions | Verificações automatizadas e rotinas de entrega |
| Testes | Vitest, PGlite e Playwright | Testes unitários, banco e automação de navegador |

## 4. Organização do código

O frontend é separado por domínio funcional. A organização geral inclui:

- `src/app`: inicialização, providers, roteador, layouts e configuração de segmentos.
- `src/components`: componentes compartilhados e elementos de interface.
- `src/modules`: domínios como autenticação, painel, vendas, documentos comerciais, entregas, produtos, preços, estoque, clientes, fornecedores, financeiro, DRE, fiscal, cardápio, configurações, ajuda, auditoria e administração.
- `src/lib`: utilitários transversais.
- `src/services`: clientes e serviços de integração.
- `src/types`: tipos compartilhados do domínio.
- `supabase/migrations`: evolução versionada do esquema e das regras SQL.
- `supabase/functions`: funções executadas no backend.
- `supabase/tests`: testes de regras e comportamento do banco.

Cada módulo deve manter suas páginas, componentes, serviços, schemas e hooks próximos de sua responsabilidade, reutilizando os componentes e serviços compartilhados quando necessário.

## 5. Multiempresa (tenancy)

O modelo é multi-tenant lógico sobre PostgreSQL:

- Registros operacionais são associados à empresa por identificadores de tenancy, como `company_id`.
- O relacionamento entre usuário e empresa define participação e perfil de acesso.
- Um usuário pode participar de mais de uma empresa, com permissões distintas em cada contexto.
- As políticas RLS são a fronteira de isolamento dos dados no banco.
- Funções de autorização e regras SQL verificam participação, permissões, módulos habilitados e estado da licença.
- Triggers e constraints protegem integridade referencial e impedem relações indevidas entre empresas.

A interface pode ocultar ações indisponíveis para melhorar a experiência, mas a autorização real precisa ser aplicada no backend.

## 6. Autorização e perfis

O sistema possui perfis e permissões por empresa. As permissões são aplicadas tanto na experiência quanto no acesso aos dados e às operações do backend.

O modelo permite definir níveis de acesso por módulo e ações, como visualizar, incluir, alterar, excluir e executar operações especiais. O proprietário mantém autoridade integral sobre a empresa; demais perfis seguem as permissões atribuídas.

Regras de autorização devem ser verificadas nas funções/RPCs e nas políticas RLS correspondentes. Não se deve confiar exclusivamente em validações do frontend.

## 7. Regras de negócio no banco

Operações críticas são executadas ou validadas no PostgreSQL, evitando que o navegador seja a autoridade final para valores ou estados.

Exemplos:

- **Pedidos e vendas:** o backend valida itens, quantidades, preços, descontos e transições de estado.
- **Idempotência:** operações que podem ser repetidas utilizam mecanismos para evitar duplicidade.
- **Estoque:** saldos decorrem de movimentações registradas, mantendo histórico operacional.
- **Financeiro:** títulos e baixas são fatos distintos; alterações relevantes preservam rastreabilidade.
- **Licenciamento:** limites e módulos são conferidos no backend.
- **Auditoria:** operações relevantes registram autoria e alterações, conforme o domínio.

As regras específicas são implementadas em migrations, funções SQL, triggers e políticas RLS.

## 8. Domínios funcionais

| Domínio | Responsabilidade |
| --- | --- |
| Vendas e pedidos | PDV, pedidos, caixa, estados e comprovantes |
| Comercial | Orçamentos, pré-pedidos, pedidos de venda e faturamento |
| Produtos e preços | Catálogo, custos, formação de preço e tabelas |
| Estoque e compras | Movimentações, depósitos, endereços, inventário e transferências |
| Entregas | Ordens, romaneios e acompanhamento operacional |
| Financeiro | Contas, recebimentos, pagamentos, fluxo de caixa e DRE |
| Fiscal | Dados fiscais, validações, documentos e integração com provedor |
| Cardápio | Catálogo público e fluxo de pedidos aplicável ao segmento |
| Configurações | Empresa, equipe, perfis, preferências e plano |
| Auditoria | Histórico de ações e alterações |
| Administração | Planos, licenças e gestão da plataforma |
| Ajuda | Artigos, módulos, segmentos e catálogo de erros |

## 9. Fluxos de dados

### Operação autenticada

1. O usuário autentica-se pelo Supabase Auth.
2. O frontend identifica o contexto da empresa e carrega os módulos autorizados.
3. A camada de serviços consulta dados por API ou RPC.
4. PostgreSQL aplica RLS, constraints, funções e triggers.
5. O resultado retorna ao frontend; atualizações em tempo real são utilizadas onde aplicável.

### Operação pública

Funcionalidades públicas, como o cardápio digital, não devem receber acesso irrestrito às tabelas. O acesso é limitado a operações públicas específicas, com validação e controles antiabuso no backend.

## 10. Integrações externas

Integrações são isoladas em serviços ou funções server-side sempre que envolvem credenciais ou operações privilegiadas.

- **Asaas:** cobrança e assinatura da plataforma, quando configurada.
- **Focus NFe:** adaptador para emissão fiscal, cuja ativação depende de credenciais, certificado e homologação.
- **ViaCEP / BrasilAPI:** consultas auxiliares de endereço e cadastro.
- **WhatsApp:** recursos de compartilhamento e comunicação disponíveis no produto; automações e provedores dependem de configuração e disponibilidade no ambiente.

Chaves privadas, tokens, certificados e URLs internas não devem ser armazenados neste repositório público ou expostos no bundle do frontend.

## 11. Central de Ajuda

A Central de Ajuda é uma área pública integrada ao frontend. O conteúdo editorial é mantido em arquivos TypeScript e imagens estáticas versionadas junto com o produto. A busca e os filtros são executados no navegador. Não há CMS ou banco de conteúdo separado nesta implementação.

A arquitetura detalhada está em [CENTRAL-DE-AJUDA.md](CENTRAL-DE-AJUDA.md).

## 12. Segurança

Princípios aplicados:

- RLS habilitada e revisada para tabelas com dados de empresas.
- Menor privilégio para funções, roles e credenciais.
- Verificação de autorização no banco e nas funções server-side.
- Segredos de integrações mantidos fora do código público e do frontend.
- Validação de entradas e integridade referencial.
- Auditoria de operações relevantes.
- Rotas internas protegidas por autenticação e autorização.
- Conteúdo público separado de dados privados de clientes.

A publicação deste documento não substitui auditoria de segurança nem garante ausência de vulnerabilidades. As políticas e funções precisam acompanhar cada nova tabela e operação.

## 13. CI/CD e infraestrutura

O frontend é compilado com Vite e publicado no Cloudflare Pages. GitHub Actions automatiza verificações de qualidade e rotinas relacionadas ao banco, conforme os workflows configurados no repositório de código.

Fluxo conceitual:

1. Alteração é versionada no Git.
2. Pipeline instala dependências e executa verificações de qualidade.
3. Testes validam lógica e regras de banco.
4. Build gera os artefatos estáticos.
5. O provedor de hospedagem publica a versão aprovada.
6. Migrations são aplicadas de forma controlada ao ambiente correspondente.

O ambiente real pode conter variáveis e serviços privados que não são descritos com valores operacionais nesta documentação.

## 14. Testes e qualidade

A estratégia de testes combina:

- Testes unitários para regras e cálculos.
- Testes de banco com PGlite para validar migrations, RLS e funções em ambiente isolado.
- Testes de interface e automação com Playwright, quando aplicável.
- Lint, verificação de tipos e build de produção.

Toda mudança em regras críticas deve incluir testes que cubram o comportamento esperado e os casos de negação de acesso.

## 15. Limites e evolução

A arquitetura prioriza simplicidade operacional, separação modular e portabilidade do PostgreSQL. A evolução pode incluir novos módulos, provedores e serviços sem exigir a divisão imediata em microsserviços.

A documentação deve ser atualizada quando houver mudanças relevantes em:

- modelo de tenancy ou permissões;
- contratos entre frontend, serviços e banco;
- migrations, funções e integrações;
- infraestrutura e pipeline;
- módulos públicos e fluxos operacionais.
