## Conectividade com a AWS  

### Amazon Virtual Private Cloud (Amazon VPC)

A Amazon VPC permite que você provisione uma seção isolada da Nuvem AWS. Nesta seção isolada, você pode definir uma rede virtual para iniciar os recursos. Em uma Virtual Private Cloud (VPC), você pode organizar seus recursos em sub-redes. Uma sub-rede é uma seção de uma VPC que pode conter recursos como instâncias do Amazon EC2.  

O Amazon Virtual Private Cloud (VPC) oferece controle total sobre seu ambiente de rede virtual, incluindo posicionamento de recursos, conectividade e segurança. A primeira etapa é criar sua VPC. Em seguida, você pode adicionar recursos a ela, como instâncias do Amazon Elastic Compute Cloud (EC2) e Amazon Relational Database Service (RDS). Por fim, você pode definir como suas VPCs se comunicam entre si, entre contas, zonas de disponibilidade (AZs) ou regiões. Nesse caso, o tráfego de rede está sendo compartilhado entre duas VPCs em cada região.  

**Gateway da Internet**

Para permitir que o tráfego público da Internet acesse sua VPC, você anexa um gateway da Internet à VPC. Um gateway da Internet é uma conexão entre uma VPC e a Internet.  

**Gateway privado virtual**  

Para acessar recursos privados em uma VPC, você pode usar um gateway privado virtual. O gateway privado virtual é o componente que permite que o tráfego protegido da Internet entre na VPC.  

Um gateway privado virtual permite estabelecer uma conexão VPN (rede virtual privada) entre a VPC e uma rede privada, como um datacenter on-premises ou uma rede corporativa interna. Um gateway privado virtual permitirá o tráfego na VPC somente se ele for proveniente de uma rede aprovada.  

### AWS Direct Connect

**AWS Direct Connect** é um serviço que permite estabelecer uma conexão privada dedicada entre seu datacenter e uma VPC. 

O AWS Direct Connect é uma solução de serviço de nuvem que facilita o estabelecimento de uma conexão de rede dedicada entre suas instalações e a AWS. Usando o AWS Direct Connect, você cria uma conexão privada entre a AWS e seu datacenter, escritório ou ambiente de colocalização. Isso pode aumentar a taxa de transferência da largura de banda e fornecer uma experiência de rede mais consistente do que as conexões baseadas na Internet.

O AWS Direct Connect é compatível com todos os serviços da AWS acessíveis pela Internet e está disponível em velocidades a partir de 50 Mbps e com aumento de escala vertical de até 100 Gbps.

## Sub-redes e listas de controle de acesso à rede

### Sub-redes

Uma sub-rede é uma seção de uma VPC na qual você pode agrupar recursos com base em necessidades operacionais ou de segurança. As sub-redes podem ser públicas ou privadas.  

**Sub-redes públicas** contêm recursos que precisam ser acessíveis pelo público, como o site de uma loja online.  

**Sub-redes privadas** contêm recursos que devem ser acessíveis apenas pela sua rede privada, como um banco de dados que contém informações pessoais dos clientes e históricos de pedidos.   

### Network ACLs (Listas de controle de acesso à rede)

Uma lista de controle de acesso à rede (ACL) é um firewall virtual que controla o tráfego de entrada e saída no nível de sub-rede.  

Cada conta da AWS inclui uma Network ACL padrão. Ao configurar sua VPC, você pode usar a Network ACL padrão da sua conta ou criar Network ACLs personalizadas.  

Por padrão, a Network ACL padrão da sua conta permite todo o tráfego de entrada e saída, mas você pode modificá-la adicionando suas próprias regras.  

Para Network ACLs personalizadas, todo o tráfego de entrada e saída é negado até que você adicione regras para especificar qual tráfego permitir.  

Network ACLs executam a filtragem de pacotes **stateless**. Elas não se lembram de nada e verificam os pacotes que atravessam a borda da sub-rede em todos os sentidos: entrada e saída.  

### Grupos de segurança

Um grupo de segurança é um firewall virtual que controla o tráfego de entrada e saída de uma instância do Amazon EC2.  

Por padrão, um grupo de segurança nega todo o tráfego de entrada e permite todo o tráfego de saída. Você pode adicionar regras personalizadas para configurar o tráfego a ser permitido ou negado.  

Os grupos de segurança executam a filtragem de pacotes **stateful**. Eles se lembram de decisões anteriores tomadas para pacotes recebidos.  

## Redes Globais

### Amazon Route 53

Amazon Route 53 é um serviço Web DNS. Oferece aos desenvolvedores e empresas uma maneira confiável de rotear os usuários finais para aplicações da Internet hospedadas na AWS.  

O Amazon Route 53 conecta solicitações de usuários à infraestrutura em execução na AWS (como instâncias do Amazon EC2 e balanceadores de carga). Ele pode rotear os usuários para a infraestrutura fora da AWS.  

Outro recurso do Route 53 é a capacidade de gerenciar os registros DNS para nomes de domínio. Você pode registrar novos nomes de domínio diretamente no Route 53. Você também pode transferir registros DNS para nomes de domínio existentes gerenciados por outras empresas de registro de domínio. Isso permite que você gerencie todos os seus nomes de domínio em um único local.  

