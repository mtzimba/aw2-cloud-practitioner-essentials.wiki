# Módulo 1 -  Conceitos

## O que é cloud computing?

Acesso a serviços sob demanda. Evita grande investimentos inicial. Provisiona os recursos conforme a necessidade. Paga pelo uso.

## Modelos de computação

Cloud
 - Todas as partes da aplicação rodando na nuvem

On premises
 - Aplicações rodando dentro de data centers. Usando virtualizações

Hybrid
 - Aplicações rodando tanto em nuvem quanto no on premises.

## Benefícios

 - Trocar investimentos iniciais por pagamento apenas pelo uso. Trocar Opex pelo Capex
 - Focar nas aplicações e nos clientes e não mais na infraestrutura
 - Parar de adivinhar a capacidade da infraestrutura
 - Economia de escala. AWS compra recurso mais barato e repassa os descontos
 - Aumento da velocidade e da agilidade
 - Global em minutos

## AWS principais categorias de serviços

 - Computação
 - Redes e CDN
 - Storage
 - Banco de Dados
 - Segurança e Compliance
 - Gerenciamento e governança 

# Módulo 2 - Infraestrutura Global

## Zonas de Disponibilidades (AZs)

 - É formada por um ou mais data centers 
 - Fornece isolamento a falhas. Uma é isolada da outra
 - Conectada por rede de alta disponibilidade e baixa latência privada da AWS

## Região

 - É formada por 3 ou mais AZs
 - Conectada por rede de alta disponibilidade e baixa latência privada da AWS

## Edge Location (Pontos de presença)

## Fatores para escolha da região

 - Compliance
 - Proximidade com o cliente
 - Serviços disponíveis 
 - Preço

## GLobal content delivey (CDN)

O Amazon CloudFront é o serviço que faz o CDN

O AWS Outposts - Estender a infra da AWS para dentro do data center da empresa. 

## Interagir com serviços da AWS

 - AWS Console
 - AWS CLI
 - SDKs

# Módulo 3 - Computação na Cloud

## Amazon EC2
 - Paga apenas pelo uso
 - Instâncias em minutos

### Tipos
 - Propostas gerais
 - Otimizado para computação
 - Otimizado para memória

### Preços
 - On-Demand - paga depois do uso sem contrato
 - Spot - uso do poder ocioso da AWS. Mas pode ser requerido a qualquer tempo - Até 90% de economia
 - Reserved - requer um contrato de 1 ano ou 3 anos - Até 75% de economia
 - Compute Saving Plan - requer um contrato de 1 ano ou 3 anos - Até 72% de economia

### AWS EC2 Auto Scaling
 - scale out /scale in (horizontal)
 - scale up / scale down (vertival)
 - pode ser escalonamento dinâmico ou preditivo
 - opção de mínimo/desejável/máximo

## Elastic Load Balancing (ELB) - gerenciado
 - Distribui o trafego automaticamente
 - Ponto único de contato com o Auto Scaling Group

## AWS messaging services
 - Amazon SNS (Amazon Simple Notification Service) - Pub/Sub - São publicadas em tópicos - gerenciado
 - Amazon SQS (Amazon Simple Queue Service) - Fila - gerenciado

## Serverless compute services
 - AWS Lambda - gerenciado - disparada por algum gatilho - paga apenas quando processa

## Container

# Módulo 4 - Armazenamento

### Block Storage
 - Instance Store - Morre com a instância
 - Amazon EBS - Amazon Block Store (Durável)
 - Bloco fixo

### Object Store
 - Dado, chave e metadado
 - Amazon Simple Store Service (S3) - regional e gerenciado
 - 11 noves de durabilidade. 99,999999999
 - objetos guardados em buckets
 - Auto escalabilidade
 - permisssão de controle do objetos

### File Store
 - Amazon Elastic File System (Amazon EFS) - gerenciável - escalável

### Banco de dados
 - Relacional e Não relacional
 - Amazon Relational Database Service (RDS) - gerenciado - escala vertical
 - Amazon Aurora - gerenciado - replica 3 azs
 - Amazon DynamoDB - Nosql - chave/valor - gerenciável - escala horizontal - mais de 10 trilhoes por dia


