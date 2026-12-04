# Laboratório AWS S3 Access Points — Gerenciamento de Acesso em Escala

Projeto de aprendizado prático com **Amazon S3 Access Points**. O laboratório demonstra como controlar o acesso a um mesmo bucket de forma granular, usando pontos de acesso por usuário, condições baseadas em tags, restrição por VPC e delegação de controle pela política do bucket.

> Este repositório documenta minha prática de estudo. Foi escrito com minhas próprias palavras e não reproduz conteúdo protegido do material original do laboratório.

## Objetivos

- Explicar o papel dos pontos de acesso do S3 como mecanismo de controle de acesso.
- Criar pontos de acesso com políticas específicas por função/usuário.
- Restringir o acesso com base em **tags de objetos** e em **VPC**.
- Delegar permissões à política do ponto de acesso por meio da política do bucket.
- Testar o comportamento com perfis diferentes na AWS CLI.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **S3 Access Point** | Endpoint de rede com política própria, anexado a um bucket |
| **Object tags** | Condição `s3:ExistingObjectTag/recordtype` para dental/xray |
| **VPC endpoint** | Gateway endpoint para que a VPC acesse S3/Access Points |
| **Bucket policy delegation** | Bucket delega controle aos access points da conta |
| **Least privilege** | DentalUser e XrayUser acessam apenas os dados da sua função |
| **Named CLI profiles** | Testes com `--profile dental_user` e `--profile xray_user` |

## Cenário

A **UmaEmpresa de Exames de Imagens** armazena registros em um bucket S3 chamado `medical-records`. Os objetos são marcados por tipo (`dental` ou `xray`). Dois novos contratados precisam de acesso restrito:

- **DentalUser**: pode listar o bucket pelo ponto de acesso e baixar apenas objetos com `recordtype=dental`.
- **XrayUser**: pode listar o bucket pelo ponto de acesso e baixar apenas objetos com `recordtype=xray`.

O acesso deve funcionar somente pela VPC, com o endpoint de VPC adequado e com uma política de bucket que delegue o controle aos pontos de acesso.

## Arquitetura

![Arquitetura do laboratório AWS S3 Access Points](images/arquitetura-s3-access-points.svg)

Diagrama original criado para este repositório a partir da descrição do laboratório.

## Pré-requisitos

- Ambiente de laboratório AWS com bucket `medical-records`, usuários IAM e instância EC2 provisionados.
- Familiaridade básica com o Console de Gerenciamento da AWS.
- Conforto para executar comandos AWS CLI em um terminal (Session Manager).
- Conhecimento prévio básico de S3, IAM e VPC ajuda, mas o laboratório é guiado.

## Passo a passo (resumo da prática)

### 1) Analisar o ambiente

1. No **IAM**, inspecionar `DentalUser` e `XrayUser`: ambos sem permissões/grupos no início.
2. No **S3**, abrir o bucket `medical-records`.
3. Verificar os objetos de exemplo:
   - arquivos `records_*.pdf` com tag `recordtype=dental`
   - arquivos `xray_*.png` com tag `recordtype=xray`
4. Confirmar que **Block Public Access** está ativado e que não há política de bucket.

### 2) Criar os pontos de acesso

**dental-ap**
1. Em **S3** → bucket → **Pontos de acesso** → **Criar ponto de acesso**.
2. Nome: `dental-ap`.
3. Origem da rede: **Virtual Private Cloud (VPC)**, informando o `VpcId` do laboratório.
4. Manter **Bloquear todo o acesso público** ativado.
5. Adicionar política permitindo ao `DentalUser`:
   - `s3:ListBucket` no ARN do access point
   - `s3:GetObject` em `object/*` **apenas** quando `s3:ExistingObjectTag/recordtype=dental`

**xray-ap**
1. Repetir o processo com nome `xray-ap`.
2. Permitir ao `XrayUser`:
   - `s3:ListBucket` no ARN do access point
   - `s3:GetObject` em `object/*` **apenas** quando `s3:ExistingObjectTag/recordtype=xray`

### 3) Criar endpoint de VPC

1. Em **VPC** → **Endpoints** → **Criar endpoint**.
2. Selecionar o serviço **S3** do tipo **Gateway**.
3. Associar à VPC e à tabela de rotas da sub-rede do laboratório.
4. Definir uma política personalizada permitindo `s3:ListBucket` e `s3:GetObject` para:
   - o bucket `medical-records`
   - os access points `dental-ap` e `xray-ap`

> Sem o endpoint de VPC, solicitações oriundas da VPC para os access points configurados como “somente VPC” falham.

### 4) Delegar controle na política do bucket

1. No bucket `medical-records`, abrir **Permissões** → **Política de bucket**.
2. Criar uma política que permita ações ao principal `*`, com a condição:
   - `s3:DataAccessPointAccount = <ACCOUNT_ID>`
3. Aplicar aos recursos do bucket e seus objetos.

Essa configuração evita manter duas políticas divergentes: o bucket aceita solicitações vindas de access points da conta, e cada access point define suas regras detalhadas.

### 5) Testar o acesso pela instância EC2

Conectar à instância via **Session Manager** e configurar variáveis:

```bash
bucket=<BUCKET_NAME>
DentalAp=arn:aws:s3:<REGION>:<ACCOUNT_ID>:accesspoint/dental-ap
XrayAp=arn:aws:s3:<REGION>:<ACCOUNT_ID>:accesspoint/xray-ap
```

**Teste base (perfil da instância):**
```bash
aws s3api list-objects-v2 --bucket $bucket --query 'Contents[].{Key: Key}'
aws s3api get-object --bucket $bucket --key records_WASD-8749317132.pdf records_WASD-8749317132.pdf
aws s3api list-objects-v2 --bucket $DentalAp --query 'Contents[].{Key: Key}'
```
- Listar/baixar direto no bucket: funciona com o role da instância.
- Listar via `DentalAp` com o role da instância: **AccessDenied** (a política do AP permite apenas `DentalUser`).

**Teste DentalUser:**
```bash
aws s3api list-objects-v2 --bucket $bucket --query 'Contents[].{Key: Key}' --profile dental_user
aws s3api list-objects-v2 --bucket $DentalAp --query 'Contents[].{Key: Key}' --profile dental_user
aws s3api get-object --bucket $DentalAp --key xray_PRAM-5741336854.png xray_PRAM-5741336854.png --profile dental_user
aws s3api get-object --bucket $DentalAp --key records_AVTR-7531421564.pdf records_AVTR-7531421564.pdf --profile dental_user
aws s3api list-objects-v2 --bucket $XrayAp --query 'Contents[].{Key: Key}' --profile dental_user
```

**Teste XrayUser (desafio):**
```bash
aws s3api list-objects-v2 --bucket $XrayAp --query 'Contents[].{Key: Key}' --profile xray_user
aws s3api get-object --bucket $XrayAp --key xray_PRAM-5741336854.png xray_PRAM-5741336854.png --profile xray_user
```

## Resultados esperados

| Ação | DentalUser | XrayUser |
|---|---:|---:|
| Listar via bucket direto | ❌ | ❌ |
| Listar via `dental-ap` | ✅ | ❌ |
| Baixar `recordtype=dental` via `dental-ap` | ✅ | ❌ |
| Baixar `recordtype=xray` via `dental-ap` | ❌ | ❌ |
| Listar via `xray-ap` | ❌ | ✅ |
| Baixar `recordtype=xray` via `xray-ap` | ❌ | ✅ |
| Baixar `recordtype=dental` via `xray-ap` | ❌ | ❌ |

## Boas práticas

- Aplicar o **menor privilégio**: cada ponto de acesso concede apenas o necessário.
- Usar **tags de objeto** para segmentar dados por categoria/sensibilidade.
- Restringir access points à **VPC** quando o acesso não precisa ser público.
- Delegar o controle do bucket aos access points para reduzir duplicidade de políticas.
- Manter **Block Public Access** ativado.
- Testar com perfis distintos para validar o comportamento real das políticas.
- Não expor IDs de conta, ARNs reais ou credenciais em repositórios públicos.

## Limpeza / encerramento

- Encerrar a sessão no Session Manager.
- Sair do console com o usuário do laboratório.
- Finalizar o laboratório para remover os recursos provisionados.
- Não deixar políticas permissivas ou access points de teste em ambientes reais.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-s3-access-points.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

---

**Data da atividade:** 02 de outubro de 2026.
