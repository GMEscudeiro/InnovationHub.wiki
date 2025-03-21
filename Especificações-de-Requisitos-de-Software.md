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

