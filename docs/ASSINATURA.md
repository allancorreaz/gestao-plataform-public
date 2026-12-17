# Assinaturas, cobrança e licenciamento

O Gario ERP possui uma estrutura de licenciamento por empresa. Os planos definem limites e módulos disponíveis, e a administração da plataforma pode ajustar a oferta comercial.

## Fluxo de cobrança

A integração com o **Asaas** foi implementada para apoiar a contratação recorrente e a atualização automática da licença após a confirmação de pagamento.

```mermaid
flowchart LR
  A[Empresa escolhe plano] --> B[Serviço de cobrança]
  B --> C[Asaas]
  C --> D[Confirmação por webhook]
  D --> E[Validação server-side]
  E --> F[Renovação da licença]
```

O backend valida os eventos recebidos e aplica a renovação. Eventos repetidos precisam ser tratados de forma idempotente para impedir que um mesmo pagamento seja processado mais de uma vez.

## Regras de licenciamento

- Os planos podem definir limites de usuários, empresas/filiais e módulos.
- A disponibilidade de módulos é validada no backend.
- A avaliação pode liberar módulos para experimentação.
- A situação da licença influencia as operações permitidas; em situações de vencimento ou suspensão, o acesso operacional pode ser limitado.
- A administração da plataforma gerencia planos, valores, módulos e condições comerciais.

## Integração e segurança

A comunicação com o Asaas é realizada por funções server-side. Chaves de API e tokens de webhook são credenciais privadas e não devem ser colocadas no frontend, em arquivos públicos ou em exemplos com valores reais.

A ativação exige configurar a conta e o ambiente corretos (sandbox ou produção), cadastrar o webhook e validar o ciclo completo de cobrança antes de disponibilizar a contratação.

## Valores e condições

Preços, limites, período de avaliação e condições comerciais podem mudar e são configuráveis pela administração da plataforma. Esta documentação não fixa valores: consulte o canal comercial para conhecer a oferta vigente.

> O processamento automático depende de integração corretamente configurada e da confirmação válida do provedor. A documentação descreve o fluxo técnico, não constitui garantia de disponibilidade do serviço de pagamento.
