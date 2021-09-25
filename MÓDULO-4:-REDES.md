### Conectividade com a AWS  

## Amazon Virtual Private Cloud (Amazon VPC)

A Amazon VPC permite que você provisione uma seção isolada da Nuvem AWS. Nesta seção isolada, você pode definir uma rede virtual para iniciar os recursos. Em uma Virtual Private Cloud (VPC), você pode organizar seus recursos em sub-redes. Uma sub-rede é uma seção de uma VPC que pode conter recursos como instâncias do Amazon EC2.  

**Gateway da Internet**

Para permitir que o tráfego público da Internet acesse sua VPC, você anexa um gateway da Internet à VPC. Um gateway da Internet é uma conexão entre uma VPC e a Internet.  

**Gateway privado virtual**  

Para acessar recursos privados em uma VPC, você pode usar um gateway privado virtual. O gateway privado virtual é o componente que permite que o tráfego protegido da Internet entre na VPC.  

Um gateway privado virtual permite estabelecer uma conexão VPN (rede virtual privada) entre a VPC e uma rede privada, como um datacenter on-premises ou uma rede corporativa interna. Um gateway privado virtual permitirá o tráfego na VPC somente se ele for proveniente de uma rede aprovada.  

## AWS Direct Connect

**AWS Direct Connect** é um serviço que permite estabelecer uma conexão privada dedicada entre seu datacenter e uma VPC. 

O AWS Direct Connect é uma solução de serviço de nuvem que facilita o estabelecimento de uma conexão de rede dedicada entre suas instalações e a AWS. Usando o AWS Direct Connect, você cria uma conexão privada entre a AWS e seu datacenter, escritório ou ambiente de colocalização. Isso pode aumentar a taxa de transferência da largura de banda e fornecer uma experiência de rede mais consistente do que as conexões baseadas na Internet.

O AWS Direct Connect é compatível com todos os serviços da AWS acessíveis pela Internet e está disponível em velocidades a partir de 50 Mbps e com aumento de escala vertical de até 100 Gbps.