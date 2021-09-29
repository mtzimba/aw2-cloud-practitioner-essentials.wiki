## Armazenamentos de instâncias

Os volumes de armazenamento a nível de bloco se comportam como discos rígidos físicos.  

Um armazenamento de instâncias fornece armazenamento temporário a nível de bloco para uma instância do Amazon EC2. Um armazenamento de instância é o armazenamento em disco fisicamente anexo ao computador host para uma instância do EC2 e, portanto, tem a mesma vida útil da instância. Quando a instância é encerrada, todos os dados no armazenamento de instâncias são perdidos.  

## Amazon Elastic Block Store (Amazon EBS)  

É um serviço que fornece volumes de armazenamento a nível de bloco que você pode usar com instâncias do Amazon EC2. Se você interromper ou encerrar uma instância do Amazon EC2, todos os dados no volume do EBS anexo permanecerão disponíveis.  

Para criar um volume do EBS, defina a configuração (como tamanho e tipo do volume) e a provisão. Depois de criar um volume do EBS, ele pode ser anexado a uma instância do Amazon EC2.  

Um snapshot do EBS é um backup complementar. Isso significa que o primeiro backup de um volume copia todos os dados. Para backups subsequentes, somente os blocos de dados que foram alterados desde o snapshot mais recente são salvos.  

Um volume do Amazon EBS armazena dados em uma única zona de disponibilidade.   

Para anexar uma instância do Amazon EC2 a um volume do EBS, tanto a instância do Amazon EC2 quanto o volume do EBS devem residir na mesma zona de disponibilidade.  

## Amazon Simple Storage Service (Amazon S3)

No armazenamento de objetos, cada objeto consiste em dados, metadados e uma chave.  

Os dados podem ser uma imagem, vídeo, documento de texto ou qualquer outro tipo de arquivo. Os metadados contêm informações sobre o que são os dados, como eles são usados, o tamanho do objeto e assim por diante. A chave de um objeto é seu identificador exclusivo.  

O Amazon Simple Storage Service (Amazon S3) é um serviço que fornece armazenamento a nível do objeto. O Amazon S3 armazena dados como objetos em buckets.  

É possível fazer upload de qualquer tipo de arquivo para o Amazon S3, como imagens, vídeos, arquivos de texto e assim por diante. Por exemplo, você pode usar o Amazon S3 para armazenar arquivos de backup, arquivos de mídia para um site ou documentos arquivados. O Amazon S3 oferece espaço de armazenamento ilimitado. O tamanho máximo de arquivo para um objeto no Amazon S3 é de 5 TB.  

Ao fazer upload de um arquivo para o Amazon S3, é possível definir permissões para controlar a visibilidade e o acesso a ele. Você também pode usar o recurso de versionamento do Amazon S3 para rastrear alterações em seus objetos ao longo do tempo.  

### Categorias de armazenamento do Amazon S3

Ao elecionar uma categoria de armazenamento do Amazon S3, considere esses dois fatores:  

* Com que frequência você planeja recuperar seus dados  
* Quão disponíveis seus dados precisam estar  

**S3 Standard**

* Projetado para dados acessados com frequência  
* Armazena dados em um mínimo de três zonas de disponibilidade  

O S3 Standard fornece alta disponibilidade para objetos. Isso o torna uma boa escolha para uma ampla gama de casos de uso, como sites, distribuição de conteúdo e análise de dados. O S3 Standard tem um custo mais alto do que outras categorias de armazenamento para dados acessados com pouca frequência e armazenamento de arquivamento.  

**S3 Standard-Infrequent Access (S3 Standard – IA)**

* Ideal para dados com pouca frequência de acesso  
* Semelhante ao S3 Standard, mas tem um preço de armazenamento mais baixo e um preço de recuperação mais alto  

O S3 Standard – IA é ideal para dados acessados com pouca frequência, mas requer alta disponibilidade quando necessário. O S3 Standard e o S3 Standard – IA armazenam dados em um mínimo de três zonas de disponibilidade. O S3 Standard – IA fornece o mesmo nível de disponibilidade do S3 Standard, mas com um preço de armazenamento mais baixo e um preço de recuperação mais alto.  

**S3 One Zone-Infrequent Access (S3 One Zone – IA)**

* Armazena dados em uma única zona de disponibilidade  
* Tem um preço de armazenamento menor do que o S3 Standard – IA  

Comparado com o S3 Standard e o S3 Standard – IA, que armazenam dados em um mínimo de três zonas de disponibilidade, o S3 One Zone – IA armazena em uma única zona de disponibilidade. Isso a torna uma boa categoria de armazenamento a se considerar caso apresente as seguintes condições:

* Você quer economizar custos com armazenamento.  
* Você pode reproduzir facilmente seus dados em caso de falha na zona de disponibilidade.  

**S3 Intelligent-Tiering (Estratificação inteligente do S3)**

* Ideal para dados com padrões de acesso desconhecidos ou em alteração  
* Requer uma pequena taxa mensal de monitoramento e automação por objeto  

Na categoria de armazenamento de S3 Intelligent-Tiering, o Amazon S3 monitora os padrões de acesso dos objetos. Se você não acessou um objeto por 30 dias consecutivos, o Amazon S3 o move automaticamente para o nível de acesso pouco frequente, o S3 Standard – IA. Se você acessar um objeto no nível de acesso pouco frequente, o Amazon S3 o moverá automaticamente para o nível de acesso frequente, S3 Standard.

**S3 Glacier**

* Armazenamento de baixo custo projetado para arquivamento de dados  
* Capaz de recuperar objetos em poucos minutos a horas  

O S3 Glacier é uma categoria de armazenamento de baixo custo ideal para o arquivamento de dados. Por exemplo, você pode usar essa categoria de armazenamento para armazenar registros arquivados de clientes ou arquivos de fotos e vídeos mais antigos.

**S3 Glacier Deep Archive**

* Categoria de armazenamento de objetos de menor custo ideal para arquivamento  
* Capaz de recuperar objetos em 12 horas  

Ao decidir entre o Amazon S3 Glacier e o Amazon S3 Glacier Deep Archive, considere a prontidão com que você precisa recuperar objetos arquivados. É possível recuperar objetos armazenados na categoria de armazenamento do S3 Glacier dentro de alguns minutos a algumas horas. Em comparação, é possível recuperar objetos armazenados na categoria de armazenamento do S3 Glacier Deep Archive em até 12 horas.  

## Amazon Elastic File System (Amazon EFS)

O Amazon Elastic File System (Amazon EFS) é um sistema de arquivos escalável usado com os serviços de Nuvem AWS e recursos on-premise (locais). À medida que você adiciona e remove arquivos, o Amazon EFS cresce e diminui automaticamente. Ele pode dimensionar sob demanda para petabytes sem interromper as aplicações.  

O Amazon EFS é um serviço regional. Ele armazena dados em e entre várias zonas de disponibilidade.   

O armazenamento duplicado permite que você acesse dados simultaneamente de todas as zonas de disponibilidade na região onde um sistema de arquivos está localizado. Além disso, os servidores locais podem acessar o Amazon EFS usando o AWS Direct Connect.  

## Amazon Relational Database Service (Amazon RDS)

O Amazon Relational Database Service (Amazon RDS) é um serviço que permite executar bancos de dados relacionais na Nuvem AWS.  

O Amazon RDS é um serviço gerenciado que automatiza tarefas como provisionamento de hardware, configuração de banco de dados, patch e backups.  

O Amazon RDS fornece inúmeras opções de segurança diferentes. Muitos mecanismos de banco de dados do Amazon RDS oferecem criptografia em repouso (protegendo os dados enquanto estão armazenados) e criptografia em trânsito (protegendo os dados enquanto estão sendo enviados e recebidos).  

### Mecanismos de banco de dados do Amazon RDS

O Amazon RDS está disponível em seis mecanismos de banco de dados, que otimizam memória, performance ou entrada/saída (E/S). Mecanismos de banco de dados compatíveis incluem:

* Amazon Aurora   
* PostgreSQL  
* MySQL  
* MariaDB  
* Oracle Database  
* Microsoft SQL Server  

## Amazon Aurora

O Amazon Aurora é um banco de dados relacional de suporte empresarial. É compatível com os bancos de dados relacionais do mySQL e PostgreSQL. É até cinco vezes mais rápido do que os bancos de dados MySQL padrão e até três vezes mais rápido do que os bancos de dados PostgreSQL padrão.  

Leve o Amazon Aurora em consideração se suas cargas de trabalho exigem alta disponibilidade. Ele replica seis cópias de seus dados em três zonas de disponibilidade e faz backup contínuo de seus dados para o Amazon S3.  

## Amazon DynamoDB

O Amazon DynamoDB é um serviço de banco de dados de chave-valor. Ele entrega uma performance de um dígito de milissegundo em qualquer dimensionamento.  

O DynamoDB não tem um servidor, o que significa que você não precisa provisionar, corrigir ou gerenciar servidores. Você também não precisa instalar, manter ou operar o software.  

À medida que o tamanho do seu banco de dados diminui ou aumenta, o DynamoDB é dimensionado automaticamente para ajustar as alterações na capacidade e, ao mesmo tempo, manter a performance consistente.   

## Amazon Redshift

O Amazon Redshift é um serviço de data warehousing (armazém de dados) que você pode usar para análise de big data. Ele oferece a capacidade de coletar dados de muitas fontes além de ajudar a entender relacionamentos e tendências em todos os seus dados.  

## AWS Database Migration Service (AWS DMS)

O AWS Database Migration Service (AWS DMS) permite migrar bancos de dados relacionais, bancos de dados não relacionais e outros tipos de armazenamentos de dados.  

Durante a migração, o banco de dados de origem permanece operacional, reduzindo o tempo de inatividade em qualquer aplicação que dependa do banco de dados.  

