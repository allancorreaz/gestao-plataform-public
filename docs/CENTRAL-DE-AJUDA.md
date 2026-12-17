# Arquitetura técnica da Central de Ajuda

## 1. Objetivo

A Central de Ajuda é a área pública de documentação operacional do Gario ERP. Ela reúne:

- Orientações de primeiros passos e processos.
- Artigos organizados por módulo.
- Conteúdo contextualizado por segmento de negócio.
- Catálogo pesquisável de mensagens de erro, causas e procedimentos de correção.
- Imagens explicativas e links para as áreas correspondentes do ERP.

## 2. Arquitetura

A Central é uma funcionalidade client-side integrada ao frontend principal. Seu conteúdo é estático e versionado junto com o código do produto. Nesta implementação, não há CMS, API independente de conteúdo ou banco de dados exclusivo para artigos.

```mermaid
flowchart TD
  VISITOR[Visitante] --> CDN[Cloudflare Pages / CDN]
  CDN --> SPA[React SPA]
  SPA --> ROUTER[React Router]
  ROUTER --> HELP[Help Center]
  HELP --> CONTENT[Artigos e módulos TypeScript]
  HELP --> SEARCH[Busca e filtros no navegador]
  HELP --> IMG[Imagens estáticas WebP]
  HELP --> LINKS[Links para rotas do ERP]
```

## 3. Rotas e acesso

As rotas públicas da Central incluem:

| Rota | Finalidade |
| --- | --- |
| `/ajuda` | Página inicial, busca e navegação |
| `/ajuda/erros` | Catálogo de erros e soluções |
| `/ajuda/modulo/:key` | Página agregadora de um módulo |
| `/ajuda/:section` | Conteúdo de uma seção |
| `/ajuda/:section/:slug` | Artigo individual |

As rotas de ajuda ficam fora da área que exige autenticação. Links que levam a telas internas do ERP continuam sujeitos às proteções de login, empresa, perfil e licença.

## 4. Organização do conteúdo

O conteúdo é mantido em arquivos TypeScript:

- **Artigos:** identificador estável (slug), seção, título, resumo, segmentos aplicáveis e blocos de conteúdo.
- **Módulos:** chave, grupo, título, caminhos do ERP, segmentos, artigos relacionados e erros associados.
- **Erros:** identificador, categoria, mensagem reconhecível, causa provável e sequência de correções.
- **Imagens:** capturas estáticas em WebP distribuídas com o frontend.

Os artigos utilizam blocos tipados, como parágrafos, subtítulos, listas, passos, dicas, avisos, tabelas, imagens, perguntas frequentes e links para conteúdo relacionado.

## 5. Busca e filtros

A busca é executada localmente no navegador sobre os dados já carregados. O texto é normalizado para permitir pesquisas sem distinção de maiúsculas/minúsculas e acentos. Os resultados consideram títulos, resumos e conteúdo textual dos artigos, além de nomes de módulos e mensagens de erro.

O filtro por segmento limita a navegação ao conteúdo aplicável àquele tipo de negócio. A preferência pode ser armazenada localmente no navegador; não representa uma configuração da conta nem altera dados do ERP.

## 6. Dependências

A Central utiliza a infraestrutura já presente no frontend:

- React e React DOM.
- React Router.
- TypeScript.
- Componentes e estilos compartilhados do produto.
- Biblioteca de ícones.
- Vitest para testes de integridade.
- Vite para build e distribuição.

Os artigos e imagens não são carregados de uma API de conteúdo. A Central compartilha a aplicação e o pipeline de publicação do Gario.

## 7. Infraestrutura e publicação

- **Hospedagem:** Cloudflare Pages, junto com o frontend principal.
- **Build:** Vite gera os arquivos estáticos de produção.
- **Rotas profundas:** a hospedagem precisa encaminhar rotas da SPA para o ponto de entrada do frontend.
- **Assets:** imagens e arquivos estáticos são publicados junto com o bundle.
- **Deploy:** alterações de conteúdo exigem validação, build e publicação de uma nova versão do frontend.

Não existe infraestrutura de hospedagem separada para a Central de Ajuda.

## 8. Segurança e privacidade

A Central é pública, mas não deve conter:

- Tokens, chaves privadas, certificados ou credenciais.
- Dados reais de clientes, empresas ou usuários.
- Identificadores internos que não sejam necessários à orientação.
- Instruções para contornar autenticação, permissões ou controles do sistema.

O conteúdo público explica o uso do produto. A autorização das telas e operações internas continua sendo aplicada pelo ERP e pelo backend.

## 9. Testes e manutenção

Os testes de integridade devem verificar, no mínimo:

- Slugs e IDs únicos.
- Referências válidas entre módulos, artigos e erros.
- Links internos que apontem para conteúdo existente.
- Existência das imagens referenciadas.
- Compatibilidade dos caminhos documentados com as rotas do ERP.

### Atualizar um artigo

1. Edite o arquivo temático correspondente no módulo de ajuda.
2. Preserve o slug quando estiver apenas revisando o conteúdo.
3. Informe os segmentos e o caminho do ERP quando aplicáveis.
4. Atualize os relacionamentos do módulo e os links para artigos relacionados.
5. Inclua imagens estáticas e atualize as referências.
6. Execute os testes, lint, verificação de tipos e build.

### Adicionar um módulo ou erro

Novos módulos devem apontar apenas para artigos e erros existentes. Novos erros devem usar IDs únicos, mensagens reconhecíveis, causas objetivas e instruções verificáveis. Atualize os testes de integridade junto com o conteúdo.

## 10. Limitações atuais

- O conteúdo é estático: mudanças exigem novo build e deploy.
- A busca é textual e local; não é semântica nem fuzzy.
- A preferência de segmento é local ao navegador.
- Não há CMS, workflow editorial ou métricas próprias de leitura e busca.
- A Central compartilha o ciclo de vida, o bundle e a infraestrutura do frontend principal.

Essas características descrevem a implementação atual e não devem ser confundidas com funcionalidades futuras.
