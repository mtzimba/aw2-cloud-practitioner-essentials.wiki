# Module 1: Cloud Concepts

## Benefícios da AWS Cloud

1. Troque as despesas de capital por despesas variáveis - Pagar pelo uso. Não é necessário um grande investimento inicial
2. Beneficie-se de grandes economias de escala - Muitos clientes do provedor de nuvem faz que o custo diminua
3. Pare de fazer suposições sobre capacidade - Facilidade de aumentara e diminuir a capacidade
4. Aumente a velocidade e a agilidade - Rápido acesso aos recursos
5. Pare de investir dinheiro em administração e manutenção de datacenters - Foco no negócio e não na infraestrutura
6. Torne-se global em minutos - menor latência para os cliente

## Aspectos econômicos da AWS

Conceito do custo total (TCO)
 - Despesas operacionais (OpEx)
 - Despesas de capital (CapEx)
 - Custos de mão de obra associados a operações on-premises
 - Impactos do custos de licenciamento de software

Operações de redução de custos:
 - Dimensionamento correto da infra]
 - Automação
 - Redução do escopo de conformidade
 - Managed Services

Principio de design de arquitetura em nuvem
 - Design à prova de falhas
 - Componentes desacoplados versus arquitetura monolítica
 - Implemente elasticidade na nuvem versus on-premises
 - Pense paralelo

## Modelos de computação em nuvem

### IaaS (Infrastructure as a Service)
A infraestrutura como serviço (IaaS) contém os componentes básicos da TI de nuvem e, normalmente, fornece acesso a recursos de rede, computadores (virtuais ou em hardware dedicado) e espaço para armazenamento de dados. A IaaS fornece o mais alto nível de flexibilidade e de controle de gerenciamento de seus recursos de TI e é bastante similar a outros recursos com os quais muitos departamentos de TI e desenvolvedores estão familiarizados atualmente.

### PaaS (Plataform as a Service)
Com a plataforma como serviço (PaaS), sua organização não precisa gerenciar a infraestrutura subjacente (geralmente hardware e sistemas operacionais), e você pode focar na implantação e no gerenciamento de suas aplicações. Isso ajuda você a se tornar mais eficiente, pois elimina suas preocupações com aquisição de recursos, planejamento de capacidade, manutenção de software, aplicação de patches ou qualquer outro tipo de trabalho pesado semelhante envolvido na execução de sua aplicação.

### SaaS (Software as a Service)
O software como serviço (SaaS) fornece um produto completo executado e gerenciado pelo provedor de serviço. Na maioria dos casos, as pessoas que se referem ao software como um serviço estão se referindo às aplicações de usuário final. Com a oferta de SaaS, você não precisa pensar em como a manutenção do serviço é feita ou como a infraestrutura subjacente é gerenciada; você só precisa pensar em como usará esse software específico.

## Modelos de implantação de computação em nuvem

### Nuvem (cloud)
Uma aplicação baseada na nuvem é totalmente implantada na nuvem e todas as partes da aplicação são executados nela. As aplicações na nuvem foram criadas nela ou movidas de uma infraestrutura existente para se beneficiarem [da computação em nuvem](https://aws.amazon.com/what-is-cloud-computing/). As aplicações baseadas na nuvem podem se beneficiar de fragmentos secundários da infraestrutura ou utilizar serviços de nível superior que reduzem as necessidades de gerenciamento, arquitetura e escalabilidade da infraestrutura principal.

### Híbrida
Uma implantação híbrida é uma maneira de conectar infraestrutura e aplicações entre recursos baseados na nuvem e recursos existentes que não se encontram na nuvem. O método mais comum de implantação híbrida é entre a nuvem e a infraestrutura existente on-premises, cujo objetivo é estender e aumentar a infraestrutura de uma organização na nuvem e, ao mesmo tempo, conectar os recursos da nuvem ao sistema interno.

### On-premises 
Às vezes, a implantação de recursos on-premises com o uso de ferramentas de gerenciamento de recursos e virtualização é chamada de “nuvem privada”. A implantação on-premises não fornece muitos benefícios como a computação em nuvem, mas algumas vezes é procurada por fornecer recursos dedicados. Na maioria dos casos, este modelo de implantação é igual à infraestrutura de TI herdada, pois usa tecnologias de gerenciamento e virtualização de aplicações para tentar aumentar a utilização de recursos.

## Infraestrutura Global

### Regiões
Uma Região da AWS é um local físico no mundo onde há várias zonas de disponibilidade. Cada Região da Amazon é completamente independente e projetada para ser totalmente isolada das outras. Isso proporciona a maior tolerância a falhas e estabilidade possível.

### Zonas de Disponibilidade (AZs)
As zonas de disponibilidade consistem em um ou mais datacenters separados, cada um com energia, rede e conectividade redundantes, alojados em instalações distintas. Essas zonas de disponibilidade oferecem a capacidade de operar aplicações e bancos de dados de produção mais altamente disponíveis, tolerantes a falhas e escaláveis do que seria possível em um único datacenter.
Cada zona de disponibilidade é isolada, mas as zonas de disponibilidade de uma região são conectadas por meio de links de baixa latência.

##  Cloud Value Framework
Permite que organizações construam um caso de negócio abrangente para computação em nuvem, medindo seu progresso em 4 dimensões de valor.

1. Economia de custos
2. Produtividade da equipe
3. Resiliência operacional
4. Agilidade nos negócios


# Module 2: Security Concepts

Modelo de responsabilidade compartilhada

O AWS Artifact oferece acesso sob demanda a relatórios de seguranças e conformidade da AWS

Cliente: Segurança na Nuvem
AWS - Segurança da Nuvem

Criptografia de Dados em Transito (passam de um local para outro)
Criptografia de dados em repouso ( dados armazenados)

Conceito do menor privilégio - Tudo é negado até que libere

AWS CloudTrail é um serviço que registra chamadas de API da AWS

AWS Config é um serviço para avaliar, analisar e auditar as configurações dos recursos da AWS

AWS Health mostra continuamente a disponibilidade dos recursos da AWS

AWS IAM - Identify and Access management

 - Uso de MFA - Autenticação com multifator. Não usar o usuário root para atividades diárias
 - Usuários
 - Grupos
 - Perfis
 - Políticas (gerenciadas e não gerenciadas)

## Segurança de Rede

 - Grupo de segurança
      Permite o tráfego com base: Porta, Protocolo e Origem e Destino. (Nível de instância)
 - Lista de controle de acesso à rede (ACLs)
      Controle o trafego com base: Porta, Protocolo e Origem e Destino. (Nível de Subnet)
 - AWS WAF (web application firewall)
      Filtra o trafego de rede em: endereços IP, cabeçalhos HTTP, Corpo HTTO e String de URI

# Module 3: Tecnologia

## Métodos de implantação

APis e SDK
AWS CLI
AWS Console
INfra como código  (IAC)

## Opções de conexão
 - Rede Privada (VPN)
 - AWS Direct Connect
 - Internet Pública

Componentes necessários para criar uma conexão Site-to-Site VPN bem-sucedida na AWS:
 - Gateway do cliente
 - Virtual private gateway

Principais serviços da AWS
 - Computação
     Entender os tipos de instâncias
 - Armazenamento
 - Redes
 - Banco de Dados


Fontes: 
https://docs.aws.amazon.com/pt_br/whitepapers/latest/aws-overview/introduction.html
https://aws.amazon.com/pt/getting-started/cloud-essentials/
