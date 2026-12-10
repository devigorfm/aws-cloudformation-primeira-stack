# ☁️ Minha Primeira Stack com AWS CloudFormation

Repositório criado para o desafio da **DIO**, com anotações, conceitos e insights da prática de **Infraestrutura como Código (IaC)** usando o **AWS CloudFormation**. A ideia é que este material sirva de apoio para estudos e para futuras implementações.

---

## 📌 Sumário

1. [O que é o AWS CloudFormation](#-o-que-é-o-aws-cloudformation)
2. [Conceitos principais](#-conceitos-principais)
3. [Anatomia de um template](#-anatomia-de-um-template)
4. [Funções intrínsecas](#-funções-intrínsecas)
5. [Laboratório prático: minha primeira stack](#-laboratório-prático-minha-primeira-stack)
6. [Ciclo de vida da stack](#-ciclo-de-vida-da-stack)
7. [Boas práticas](#-boas-práticas)
8. [Custos](#-custos)
9. [Insights e aprendizados](#-insights-e-aprendizados)
10. [Referências](#-referências)

---

## 🧠 O que é o AWS CloudFormation

O **AWS CloudFormation** é o serviço de **Infraestrutura como Código** da AWS. Em vez de criar recursos clicando no console, você descreve tudo o que precisa (buckets, tabelas, redes, servidores, permissões) em um arquivo **YAML ou JSON**, e a AWS cria, atualiza e remove esses recursos de forma automática e organizada.

**Por que usar IaC:**
- **Reprodutibilidade**: o mesmo template cria ambientes idênticos (dev, homologação, produção)
- **Versionamento**: a infraestrutura fica no Git, com histórico de mudanças
- **Automação**: nada de passo a passo manual sujeito a erros
- **Rollback**: se algo falhar na criação, a AWS desfaz tudo automaticamente
- **Documentação viva**: o template mostra exatamente o que existe na conta

---

## 📚 Conceitos principais

| Conceito | Descrição |
|---|---|
| **Template** | Arquivo YAML/JSON que descreve os recursos. |
| **Stack** | O conjunto de recursos criados a partir de um template, gerenciado como uma unidade. |
| **Change Set** | Prévia das mudanças antes de atualizar uma stack ("o que vai ser criado, alterado ou removido"). |
| **Parameters** | Valores informados na hora de criar a stack, deixando o template reutilizável. |
| **Outputs** | Valores devolvidos pela stack (nome do bucket, ARN, URL...). |
| **Drift Detection** | Detecta quando alguém alterou um recurso manualmente, fora do CloudFormation. |
| **StackSets** | Implantam a mesma stack em várias contas e regiões. |
| **Nested Stacks** | Stacks dentro de stacks, para dividir templates grandes. |

---

## 🧩 Anatomia de um template

```yaml
AWSTemplateFormatVersion: "2010-09-09"   # Versão do formato
Description: O que esta stack faz        # Descrição

Parameters:   # Entradas configuráveis
Mappings:     # Tabelas de valores fixos (ex.: AMI por região)
Conditions:   # Regras para criar recursos ou valores condicionalmente
Resources:    # ⚠️ Única seção obrigatória: os recursos da AWS
Outputs:      # Valores exportados ao final
```

Cada recurso segue o formato:

```yaml
NomeLogico:
  Type: AWS::Servico::Recurso
  Properties:
    Propriedade: valor
```

---

## 🔧 Funções intrínsecas

| Função | Para que serve | Exemplo |
|---|---|---|
| `!Ref` | Retorna o valor de um parâmetro ou o ID de um recurso | `!Ref BucketArquivos` |
| `!GetAtt` | Retorna um atributo de um recurso | `!GetAtt BucketArquivos.Arn` |
| `!Sub` | Monta textos com variáveis | `!Sub "${NomeProjeto}-${Ambiente}"` |
| `!If` | Escolhe um valor com base em uma condição | `!If [EhProducao, true, false]` |
| `!Equals` / `!Not` | Comparações usadas em `Conditions` | `!Equals [!Ref Ambiente, prod]` |
| `!ImportValue` | Usa um output exportado por outra stack | `!ImportValue minha-stack-Bucket` |

Pseudo-parâmetros úteis: `AWS::AccountId`, `AWS::Region`, `AWS::StackName`.

---

## 🧪 Laboratório prático: minha primeira stack

O template completo está em [`template/primeira-stack.yaml`](template/primeira-stack.yaml) e foi validado com o [`cfn-lint`](https://github.com/aws-cloudformation/cfn-lint).

### Recursos criados

```mermaid
flowchart LR
    T[[primeira-stack.yaml]] --> S{{Stack CloudFormation}}
    S --> B[(S3 Bucket<br/>versionado + criptografado)]
    S --> D[(DynamoDB<br/>sob demanda)]
    S --> N[SNS Topic<br/>notificações]
    N -. opcional .-> E[Assinatura por e-mail]
```

| Recurso | Tipo | Destaques |
|---|---|---|
| `BucketArquivos` | `AWS::S3::Bucket` | Versionamento, criptografia AES-256, bloqueio de acesso público, lifecycle para Glacier após 90 dias |
| `TabelaRegistros` | `AWS::DynamoDB::Table` | Cobrança `PAY_PER_REQUEST`; *Point-in-time recovery* ligado só em produção |
| `TopicoNotificacoes` | `AWS::SNS::Topic` | Tópico para enviar notificações |
| `AssinaturaEmail` | `AWS::SNS::Subscription` | Criado **somente** se um e-mail for informado (uso de `Condition`) |

### Parâmetros

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `NomeProjeto` | `dio-primeira-stack` | Prefixo dos recursos (minúsculas, números e hifens) |
| `Ambiente` | `dev` | `dev`, `hml` ou `prod` |
| `EmailNotificacao` | *(vazio)* | E-mail opcional para receber as notificações |

### Como criar a stack pelo console

1. Acesse **CloudFormation → Create stack → With new resources (standard)**.
2. Escolha **Upload a template file** e envie o `primeira-stack.yaml`.
3. Dê um nome à stack (ex.: `dio-primeira-stack`) e preencha os parâmetros.
4. Avance as telas e clique em **Submit**.
5. Acompanhe a aba **Events** até o status `CREATE_COMPLETE`.
6. Veja os valores gerados na aba **Outputs**.

### Como criar a stack pelo AWS CLI

```bash
# Validar o template
aws cloudformation validate-template \
  --template-body file://template/primeira-stack.yaml

# Criar a stack
aws cloudformation deploy \
  --template-file template/primeira-stack.yaml \
  --stack-name dio-primeira-stack \
  --parameter-overrides Ambiente=dev EmailNotificacao=seu-email@exemplo.com

# Ver os outputs
aws cloudformation describe-stacks \
  --stack-name dio-primeira-stack \
  --query "Stacks[0].Outputs" --output table

# Remover tudo ao final (evita custos)
aws cloudformation delete-stack --stack-name dio-primeira-stack
```

> ⚠️ O bucket precisa estar **vazio** para que o `delete-stack` consiga removê-lo. Como ele é versionado, apague também as versões antigas dos objetos.

### Capturas de tela

> As imagens ficam na pasta [`/images`](images/).

| Etapa | Imagem |
|---|---|
| Upload do template | `images/01-upload-template.png` |
| Eventos até `CREATE_COMPLETE` | `images/02-create-complete.png` |
| Aba Outputs | `images/03-outputs.png` |

---

## 🔄 Ciclo de vida da stack

| Status | Significado |
|---|---|
| `CREATE_IN_PROGRESS` | Recursos sendo criados |
| `CREATE_COMPLETE` | Stack criada com sucesso |
| `ROLLBACK_IN_PROGRESS` / `ROLLBACK_COMPLETE` | Algo falhou na criação e a AWS desfez tudo |
| `UPDATE_IN_PROGRESS` / `UPDATE_COMPLETE` | Stack sendo atualizada / atualizada |
| `UPDATE_ROLLBACK_COMPLETE` | A atualização falhou e voltou ao estado anterior |
| `DELETE_COMPLETE` | Stack removida |

Para **atualizar** uma stack com segurança, o ideal é criar um **Change Set**, revisar o que vai mudar (especialmente recursos marcados como *Replacement*) e só então executar.

---

## ✅ Boas práticas

- **Nunca** coloque senhas ou chaves no template: use **Secrets Manager** ou **SSM Parameter Store**.
- Use **Parameters** e **Conditions** para reaproveitar o mesmo template em vários ambientes.
- Defina **`DeletionPolicy`** (`Retain` ou `Snapshot`) para dados importantes em produção.
- Valide sempre com `aws cloudformation validate-template` ou `cfn-lint` antes do deploy.
- Use **Change Sets** antes de atualizar stacks em produção.
- Ative a **proteção contra exclusão** (*termination protection*) em stacks críticas.
- Evite alterar recursos manualmente; use o **Drift Detection** para encontrar diferenças.
- Coloque **tags** em todos os recursos para facilitar a gestão de custos.

---

## 💰 Custos

- O **CloudFormation em si é gratuito** para recursos da AWS: você paga apenas pelos recursos criados.
- Neste laboratório:
  - **S3**: cobrado por armazenamento e requisições (fica praticamente zerado com poucos arquivos).
  - **DynamoDB** sob demanda: cobrado por leitura e escrita realizadas.
  - **SNS**: o *free tier* cobre um bom volume de notificações por e-mail.
- 💡 Ao terminar os testes, **delete a stack** para não deixar nada cobrando.

---

## 💡 Insights e aprendizados

- Ver a infraestrutura como **código versionado** muda a forma de pensar: o template vira a fonte da verdade.
- O **rollback automático** dá segurança: se um recurso falha, nada fica "pela metade".
- `!Sub` com `${AWS::AccountId}` resolve o problema de nomes de bucket únicos no mundo inteiro.
- **Conditions** permitem criar recursos opcionais (como a assinatura de e-mail) sem duplicar templates.
- A aba **Events** é a melhor ferramenta de depuração: mostra exatamente qual recurso falhou e por quê.
- **Outputs exportados** permitem que outras stacks reutilizem recursos com `!ImportValue`.
- Alterar um recurso pelo console depois de criá-lo pelo CloudFormation gera *drift* e dor de cabeça.

### Possíveis melhorias

- [ ] Adicionar uma **VPC** com subnets pública e privada
- [ ] Criar uma **função Lambda** que grava na tabela quando um arquivo chega no bucket
- [ ] Separar o template em **Nested Stacks**
- [ ] Automatizar o deploy com **GitHub Actions** ou **CodePipeline**
- [ ] Comparar a mesma infraestrutura escrita em **Terraform** e **AWS CDK**

---

## 📖 Referências

- [Documentação oficial do AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/)
- [Referência de tipos de recursos](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
- [Funções intrínsecas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github)

---

Feito como parte do bootcamp da **DIO** 🚀
