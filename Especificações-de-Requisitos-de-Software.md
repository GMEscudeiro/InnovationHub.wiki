## Modelo de processo de software
O modelo de Desenvolvimento Incremental foi escolhido para a InnovationHub porque prioriza a usabilidade e a experiência do usuário. A plataforma será aprimorada continuamente, com novas funcionalidades sendo entregues em etapas, garantindo que cada atualização seja baseada no feedback dos usuários.
## Stakeholders
Dentre os Stakeholders do nosso sistema, podemos citar:
* Investidores: Esses serão um dos principais stakeholders do software, pois poderão utilizar nossa plataforma para encontrar potenciais de investimento.
* Empresários: Outro stakeholder influenciado diretamente pelo sistema, eles serão os anunciantes da nossa plataforma, onde podem encontrar investidores interessados.
* Empresas de recomendação de investimentos: Um dos stakeholders afetados indiretamente pelo sistema, nossa plataforma oferece uma maneira mais simples e rápida de encontrar empresas para se investir, portanto se torna um possível concorrente.
## Técnica de Coleta de Requisitos
A técnica de coleta de requisitos escolhida para a InnovationHub foi o Brainstorming, pois permite reunir ideias de forma colaborativa e criativa, garantindo que a plataforma atenda às reais necessidades do mercado. A troca de insights entre desenvolvedores e especialistas do mercado de investimentos possibilita a criação de funcionalidades relevantes e garante melhor usabilidade para o usuário final.
## Requisitos do Software
### Requisitos Funcionais e Regras de Negócio
RF1: Se cadastrar na plataforma como anunciante/investidor.
* RN01: Os usuários da plataforma só podem ser capazes de utilizar os recursos se tiverem uma conta cadastrada.
* RN02: O usuário não pode avançar sem confirmar o e-mail e validar sua identidade.
***
RF2: Como investidor, definir áreas de interesse de negócio.
* RN03: O investidor deve selecionar pelo menos uma área de interesse de negócio durante o processo de cadastro ou edição de perfil.
***
RF3: Como investidor, ver catálogo de empresas anunciadas.
* RN04: O catálogo só exibirá empresas que estejam ativas e com o anúncio validado e pago.
* RN05: O catálogo deve permitir filtros por área de interesse, tipo de negócio e localização, otimizando a busca.
***
RF4: Como anunciante, cadastrar empresa na plataforma.
* RN06: Empresas ilegais ou de setores proibidos não serão permitidas na plataforma.
* RN07: Os dados da empresa anunciada devem ser reais e garantidos por meio de documentos.
* RN08: O usuário anunciante deve ser capaz de criar um anuncio somente se tiver um meio de pagamento cadastrado.
***
RF5: Como anunciante, pagar a taxa do anuncio.
* RN09: O anúncio não será exibido até que o pagamento seja confirmado e processado com sucesso.
* RN10: O pagamento da taxa será recorrente mensalmente para manter o anúncio ativo, podendo ser cancelado a qualquer momento.
***
RF6: Utilizar o chat da plataforma para realizar as negociações. 
* RN11: O processo de negociação deverá ser realizado entre os usuários e a plataforma não interfere no processo.
* RN12: O histórico de conversas deverá estar disponível para futuras avaliações e feedbacks entre as partes.
***
RF7: Avaliar o outro membro da negociação.
* RN13: A avaliação será obrigatória para permitir o fechamento do chat, mas a não realização da avaliação não impedirá o término da negociação.
***
RF8: Como investidor, avaliar a área de negócio.
* RN14: A avaliação será obrigatória para permitir o fechamento da negociação.
***
### Requisitos não Funcionais
* RNF1: Garantir que todos os anúncios sejam armazenados corretamente.
* RNF2: As contas dos usuários serão protegidas por senhas e ADF (Autenticação de dois fatores).
* RNF3: A plataforma deve estar disponível 99,9% do tempo. 
* RNF4: A plataforma deve ter fácil acesso e uma interface agradável.
* RNF5: A plataforma deverá funcionar nos sistemas operacionais: Android, IOS, MacOS, Windows e Linux
* RNF6: O sistema será hospedado na nuvem, garantindo acesso pela internet.
* RNF7: O desenvolvimento será feito pelas linguagens, HTML, CSS, JavaScript
* RNF8: O sistema deverá conter um banco de dados para armazenar os dados dos usuários e os anúncios
* RNF9: A plataforma deverá atender a LGPD
* RNF10: Garantir que os usuários mantenham respeito mútuo durante as negociações
* RNF11: O serviço de feedback deve garantir a honestidade na avaliação do outro usuário.
***
### História de Usuários
* 1: Como anunciante, quero me cadastrar na plataforma, porque quero anunciar minha empresa para investidores.

-Dado que eu seja um anunciante novo na plataforma, quando clicar para me cadastrar e inserir dados pessoais e da empresa válidos, então terei um perfil na plataforma.

* 2: Como investidor, quero me cadastrar na plataforma, porque quero encontrar novos negócios e ideias para investir.

   -Dado que eu seja um investidor novo na plataforma, quando clicar para me cadastrar e inserir os dados pessoais e minhas áreas de interesse, então terei um perfil na plataforma.

* 3: Como investidor, quero ver um catálogo de anúncios, porque quero ter ampla escolha de negócios para escolher aquele que me trará lucro.

   -Dado que eu seja um investidor cadastrado na plataforma, quando eu clicar para ver os anúncios da plataforma, então terei o meu catálogo personalizado com negócios nas minhas áreas de interesse.

* 4: Como anunciante, quero poder anunciar minha empresa/ideia, porque busco investidores que me ajudarão com meu negócio.

   -Dado que eu seja um anunciante cadastrado na plataforma, quando eu clicar para anunciar uma nova empresa/ideia e preencher com dados válidos, então terei um link para o pagamento da taxa de anúncio.

* 5: Como anunciante, quero poder realizar o pagamento da taxa de anuncio, porque desejo manter meu anuncio ativo na plataforma.

   -Dado que eu seja um anunciante, quando clicar no link de pagamento da taxa e preencher com os meus dados de pagamento, então terei o meu anúncio criado e ativo na plataforma.


* 6: Como anunciante, quero poder ter uma dashboard com as informações dos meus anúncios, porque desejo saber o quanto a plataforma me ajuda a alcançar investidores.

  -Dado que eu seja um anunciante cadastrado na plataforma e com anúncios ativos, quando acessar minha dashboard de anúncios, então quero ter as informações sobre meus anúncios ativos, como visualizações, contatos e desempenho dos anúncios. 7: Como anunciante/investidor, quero poder utilizar um chat para entrar em contato com o outro membro da negociação, porque desejo fechar negócio com clareza das propostas.

* 7: Como anunciante/investidor, quero poder utilizar um chat para entrar em contato com o outro membro da negociação, porque desejo fechar negócio com clareza das propostas.

-Dado que eu seja um usuário na plataforma, quando acessar o chat da plataforma, então terei um espaço para conversar com outro membro da negociação e fechar um negócio.

* 8: Como anunciante/investidor, quero avaliar o outro membro da negociação após fechar negócio, porque quero que os outros usuários possam saber da sua reputação.

  -Dado que eu seja um usuário na plataforma, quando terminar a negociação e acessar a tela de feedback e preencher com a minha avaliação, então a reputação do outro usuário será atualizada.

* 9: Como investidor, desejo avaliar a área de negócio na qual acabei de negociar, porque quero continuar recebendo ou não anúncios na mesma área.

  -Dado que eu seja um investidor, quando terminar a negociação e acessar a tela de feedback e preencher com a minha avaliação, então a plataforma passará a considerar a minha avaliação.
