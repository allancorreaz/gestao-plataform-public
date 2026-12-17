# WhatsApp e comunicação de pedidos

O Gario ERP possui uma integração para conectar uma conta de WhatsApp por empresa e apoiar o envio de atualizações relacionadas aos pedidos, além de respostas automáticas previstas no fluxo configurado.

## Arquitetura resumida

A implementação utiliza uma função server-side para administrar a conexão e receber eventos, uma fila de mensagens no banco e um serviço de integração externo.

```mermaid
flowchart TD
  ORDER[Evento de pedido] --> QUEUE[Fila de mensagens]
  CRON[Agendador] --> WORKER[Função server-side]
  QUEUE --> WORKER
  WORKER --> EVO[Evolution API]
  EVO --> WA[WhatsApp]
  WA --> WEBHOOK[Webhook de entrada]
  WEBHOOK --> HANDLER[Função server-side]
```

Cada empresa possui configuração própria de conexão e preferências de mensagens. O processamento é feito no backend; credenciais não devem ser expostas no navegador.

## Atenção: integração não oficial

A Evolution API conecta-se ao WhatsApp por um mecanismo não oficial. Isso pode contrariar os termos e políticas da plataforma e gerar instabilidade, desconexão ou restrições/bloqueio do número.

Antes de habilitar:

- Avalie o risco para o número comercial.
- Utilize um número dedicado ao negócio.
- Respeite consentimento, privacidade e solicitações de interrupção de mensagens.
- Evite disparos em massa, spam e contatos não solicitados.
- Monitore falhas, desconexões e a fila de mensagens.

A CTRL+3 não recomenda tratar essa integração como equivalente à API oficial da Meta.

## Configuração

A conexão depende de um servidor Evolution API acessível, credenciais privadas, webhook e agendamento do processamento da fila. Esses componentes devem ser configurados por um administrador autorizado no ambiente de infraestrutura.

Este repositório público não publica chaves, tokens, endereços internos ou arquivos de configuração operacional. Consulte a documentação técnica privada e os responsáveis pela implantação para procedimentos de provisionamento.

## Estado e limitações

A disponibilidade do envio automático depende de todos os componentes estarem configurados e saudáveis: banco, agendador, função server-side, serviço Evolution e conexão do número.

A API oficial WhatsApp Business Platform / Cloud API é uma alternativa para uma integração alinhada ao ecossistema oficial da Meta, mas requer configuração, aprovação e custos conforme as políticas vigentes.
