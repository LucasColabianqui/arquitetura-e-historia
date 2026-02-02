# Arquitetura e História do Software

## Introdução
A arquitetura de software define a estrutura fundamental de um sistema, estabelecendo como seus componentes são organizados, como se comunicam e quais regras orientam sua evolução. Um dos principais desafios é decompor sistemas complexos em partes menores, com responsabilidades bem definidas, promovendo organização, manutenibilidade e escalabilidade :contentReference[oaicite:0]{index=0}.

## Evolução Histórica da Arquitetura de Software

### Era do Mainframe
Inicialmente, os sistemas eram centralizados em um único computador poderoso (mainframe). Programas, dados e arquivos estavam fortemente acoplados, e os usuários acessavam o sistema por meio de terminais simples. Apesar de eficiente para a época, esse modelo apresentava baixa flexibilidade e forte dependência de uma única máquina :contentReference[oaicite:1]{index=1}.

### Modelo Cliente-Servidor
Com a evolução das redes, surgiu o modelo cliente-servidor, no qual o cliente faz requisições e o servidor responde. Esse modelo trouxe maior flexibilidade e iniciou a separação de responsabilidades, permitindo que um cliente se comunicasse com diferentes servidores especializados :contentReference[oaicite:2]{index=2}.

### Arquitetura em Duas Camadas (2-Tier)
Nesse modelo, o cliente contém tanto a interface quanto as regras de negócio, conectando-se diretamente ao banco de dados. Embora simples e eficiente para sistemas pequenos, apresenta dificuldades de manutenção, pois qualquer alteração nas regras exige reinstalação do sistema em todas as máquinas clientes :contentReference[oaicite:3]{index=3}.

### Arquitetura em Três Camadas (3-Tier)
A arquitetura em três camadas separa a interface do usuário, as regras de negócio (servidor de aplicação) e o banco de dados. Essa abordagem facilita a manutenção, pois alterações nas regras de negócio passam a ser centralizadas no servidor de aplicação, refletindo automaticamente para todos os usuários :contentReference[oaicite:4]{index=4}.

### Arquitetura em Quatro Camadas (4-Tier)
Com a popularização da web, surgiu a arquitetura em quatro camadas, incorporando o navegador e o servidor web. A interface passou a ser acessada via browser, eliminando a necessidade de instalação local e reduzindo custos operacionais. Esse modelo promove maior desacoplamento, atualizações centralizadas e flexibilidade tecnológica :contentReference[oaicite:5]{index=5}.

## Estilos Arquiteturais e Padrões Arquiteturais
O texto diferencia estilos arquiteturais, que definem a estrutura macro do sistema (como Monolítico, Cliente-Servidor e Microsserviços), dos padrões arquiteturais, que oferecem soluções reutilizáveis para problemas recorrentes dentro desses estilos, como MVC, Clean Architecture e Arquitetura Hexagonal :contentReference[oaicite:6]{index=6}.

## MVC e suas Limitações
O padrão MVC (Model-View-Controller) foi amplamente adotado por sua simplicidade e organização inicial. Contudo, com o crescimento dos sistemas, surgiram problemas como alto acoplamento, dificuldade de testes automatizados, baixo reuso de regras de negócio e limitações de escalabilidade, evidenciando a necessidade de arquiteturas mais robustas :contentReference[oaicite:7]{index=7}.

## Princípios de Qualidade de Software
Para enfrentar esses desafios, o texto enfatiza conceitos como alta coesão, baixo acoplamento e a aplicação dos princípios SOLID. Esses princípios contribuem para sistemas mais testáveis, manuteníveis e preparados para evolução contínua :contentReference[oaicite:8]{index=8}.

## Arquiteturas Modernas
São apresentadas arquiteturas mais avançadas, como:
- **Arquitetura em Camadas Lógicas com Inversão de Dependência**, que protege o domínio de detalhes de infraestrutura;
- **Arquitetura Hexagonal**, que isola o núcleo da aplicação por meio de portas e adaptadores;
- **Clean Architecture**, que organiza o sistema em camadas concêntricas com dependências apontando para o núcleo, garantindo flexibilidade, testabilidade e longevidade;
- **Microserviços**, voltados para escalabilidade, autonomia de times e resiliência, apesar do aumento da complexidade operacional :contentReference[oaicite:9]{index=9}.

## Conclusão
O material demonstra que a arquitetura de software evoluiu para atender às crescentes demandas de complexidade, escalabilidade e manutenção. Mais do que tecnologias, uma boa arquitetura é fundamentada em princípios, separação clara de responsabilidades e proteção das regras de negócio, garantindo sistemas sustentáveis e preparados para o futuro :contentReference[oaicite:10]{index=10}.
