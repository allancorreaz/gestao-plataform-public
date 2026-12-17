# Fiscal: NF-e, NFC-e e NFS-e

O módulo fiscal do Gario ERP organiza os dados e validações necessários para preparar documentos fiscais eletrônicos. A emissão efetiva depende de configuração por empresa, credenciais válidas, certificado digital quando exigido e homologação com o provedor e os órgãos fiscais.

## Escopo funcional

| Etapa | Responsabilidade |
| --- | --- |
| Emitente | Cadastro dos dados da empresa e parâmetros fiscais. |
| Produtos e serviços | Classificação fiscal, códigos e informações necessárias à operação. |
| Destinatário | Dados cadastrais e fiscais do cliente. |
| Preparação | Montagem do documento a partir da operação comercial e dos dados cadastrados. |
| Validação | Verificações de preenchimento e consistência antes da transmissão. |
| Emissão | Envio ao provedor fiscal configurado, quando habilitado. |
| Retorno | Registro de status e documentos retornados pelo provedor. |
| Cancelamento | Solicitação de cancelamento conforme regras e prazos aplicáveis. |

## Tipos contemplados

- **NF-e:** operações com mercadorias.
- **NFC-e:** operações de venda ao consumidor final, conforme regras estaduais.
- **NFS-e:** prestação de serviços, conforme regras municipais e padrão do provedor.

A disponibilidade de cada modelo depende da legislação aplicável, do município/estado, do enquadramento do emitente e da integração habilitada.

## Integração e ativação

O projeto possui estrutura de integração com provedor fiscal e função server-side para processar solicitações. A ativação em produção não deve ser presumida: é necessário configurar o provedor, cadastrar o estabelecimento, fornecer certificado e credenciais de forma segura, parametrizar a operação e validar o fluxo em homologação.

Nenhuma chave privada, token, certificado ou URL interna deve ser publicada neste repositório. A configuração operacional deve ser realizada apenas por pessoas autorizadas no ambiente protegido.

## Responsabilidades fiscais

O Gario auxilia na organização e validação técnica dos dados, mas não substitui a orientação contábil ou fiscal. A empresa emissora e seu contador são responsáveis por confirmar NCM, NBS, CFOP, CST/CSOSN, alíquotas, códigos de serviço, regras locais e demais parâmetros tributários.

Antes de emitir em produção, valide o cenário completo em ambiente de homologação e confirme as exigências vigentes com o contador e com o provedor.
