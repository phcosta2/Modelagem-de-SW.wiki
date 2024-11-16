### Especificação dos Casos de Uso


### UC-01: Gerenciar Usuários do Sistema
| Identificação | UC-01: Gerenciar Usuários do Sistema |
| -- | -- |
| **Função**| Permitir o controle centralizado de elevadores a partir da sala de comando, incluindo o gerenciamento de usuários de controle. |
| **Atores** | Usuário Master, Administrador do Sistema, Sistema |
| **Pré-condição** | Usuário autenticado como Master ou Administrador. |
| **Pós-condição** | Usuários são gerenciados e as mudanças são registradas em log. |
| Fluxo Principal | 1- O usuário Master ou Administrador acessa a opção "Gerenciar Usuários".<br>2- O sistema exibe a lista de usuários e suas permissões.<br>3- O usuário escolhe adicionar, remover ou editar um usuário.<br>4- O sistema solicita as informações para a operação. <br> 5- O usuário confirma a operação.<br> 6- O sistema salva as mudanças e atualiza a lista de usuários.<br> 7-  A ação é registrada em um log auditável. |
| Fluxo Alternativo |  |
| Fluxo de Exceção | 1a- Se o usuário não tiver permissão, o sistema exibe uma mensagem de erro.<br> 5a- O sistema exibe uma mensagem de erro e solicita tentar novamente mais tarde. |


### UC-02: Logar no Sistema de Controle
| Identificação | UC-02: Logar no Sistema de Controle |
| -- | -- |
| **Função**       | Autenticar usuários do sistema de controle. |
| **Atores**       | Usuário Master, Administrador do Sistema, Sistema |
| **Pré-condição** | O sistema deve estar acessível. |
| **Pós-condição** | O usuário tem acesso conforme sua permissão. |
| Fluxo Principal | 1- O usuário acessa a tela de login.<br>2- O sistema solicita nome de usuário e senha.<br>3- O usuário insere os dados e confirma.<br>4- O sistema valida os dados e concede acesso.|
| Fluxo Alternativo |  |
| Fluxo de Exceção | 4a-  sistema exibe uma mensagem de erro para nome de usuário ou senha incorretos.<br> 4b- Após várias tentativas falhas, o sistema bloqueia temporariamente o usuário. |


### UC-03: Registrar Ações de Comando
| Identificação | UC-03: Registrar Ações de Comando |
| -- | -- |
| **Função**       | Registrar todas as ações dos usuários no sistema para auditoria. |
| **Atores**       | Sistema |
| **Pré-condição** | Ação do usuário é executada com sucesso. |
| **Pós-condição** | A ação é registrada em log. |
| Fluxo Principal | 1- O sistema detecta uma ação executada. <br>2- O sistema coleta os dados da ação (usuário, data, tipo de ação).<br>3- O sistema registra a ação em um log seguro e auditável.|
| Fluxo Alternativo |  |
| Fluxo de Exceção |   |



### UC-04: Chamar Elevador via Botoeira Externa
| Identificação | UC-04: Chamar Elevador via Botoeira Externa |
| -- | -- |
| **Função**       | Permitir aos usuários chamar o elevador através de um painel externo e selecionar o andar desejado. |
| **Atores**       | Usuário, Sistema |
| **Pré-condição** | Elevador disponível e sistema operacional. |
| **Pós-condição** | O elevador responde ao comando e se move até o andar solicitado. |
| Fluxo Principal | 1- O usuário pressiona o botão de chamada. <br>2- O sistema registra a chamada e informa o elevador disponível.<br>3- O elevador se move até o andar solicitado.|
| Fluxo Alternativo | 3a- Se todos os elevadores estiverem ocupados, um o usuário deverá esperar até que um elevador desocupe e vá até seu andar |
| Fluxo de Exceção |   |


### UC-05: Configurar Elevadores e Andares
| Identificação | UC-05: Configurar Elevadores e Andares |
| -- | -- |
| **Função**       | Permitir ao administrador configurar o acesso exclusivo aos andares VIP, definindo a utilização de reconhecimento facial para controlar o acesso a esses andares. |
| **Atores**       | Administrador do Sistema, Sistema |
| **Pré-condição** | O administrador deve estar autenticado com permissões para configuração. |
| **Pós-condição** | A configuração de acesso VIP é salva, e apenas usuários autorizados podem acessar os andares VIP mediante reconhecimento facial. |
| Fluxo Principal | 1- O administrador acessa a opção "Configurar Elevadores e Andares" no sistema. <br>2- O sistema exibe uma interface para configurar a quantidade de elevadores e a divisão de andares atendidos por cada elevador.<br>3- O administrador seleciona o número de elevadores e atribui os andares que cada elevador atenderá<br> 4- O administrador confirma a configuração.<br> 5- O sistema salva as configurações e aplica as mudanças para os elevadores da unidade. 6- O sistema exibe uma mensagem de confirmação e a configuração é registrada no log.|
| Fluxo Alternativo | 2a- Se o administrador optar por usar uma configuração padrão, o sistema sugere a distribuição mais comum de elevadores, sem divisão por blocos/andares. |
| Fluxo de Exceção |   |


### UC06: Configurar Acesso VIP
| Identificação | UC06 - Configurar Acesso VIP |
| -- | -- |
| **Função**       | Permitir ao administrador configurar o acesso exclusivo aos andares VIP, definindo a utilização de reconhecimento facial para controlar o acesso a esses andares. |
| **Atores**       | Administrador do Sistema, Sistema |
| **Pré-condição** | O administrador deve estar autenticado com permissões para configuração. |
| **Pós-condição** | A configuração de acesso VIP é salva, e apenas usuários autorizados podem acessar os andares VIP mediante reconhecimento facial. |
| Fluxo Principal | 1- O administrador acessa a opção "Configurar Acesso VIP" no sistema. <br>2- O sistema exibe uma interface para definir quais andares são VIP e ativar o reconhecimento facial para controle de acesso.<br>O administrador seleciona os andares que terão acesso restrito e ativa o recurso de reconhecimento facial. <br> 4- O administrador salva as configurações.<br> 5- O sistema aplica as configurações e confirma que apenas usuários autorizados poderão acessar esses andares mediante reconhecimento facial.<br> 6- O sistema exibe uma mensagem de confirmação e registra a configuração no log de atividades.|
| Fluxo Alternativo | 2a-  Se os andares VIP já estiverem configurados, o sistema exibe a configuração atual, permitindo ajustes.<br> 2b- O administrador pode manter as configurações atuais ou atualizar os andares VIP e os usuários autorizados para o acesso. |
| Fluxo de Exceção |   |


### UC07: Indicar Andar e Sentido de Movimento
| Identificação | UC07 - Indicar Andar e Sentido de Movimento |
| -- | -- |
| **Função**       | Exibir o andar atual e o sentido de movimento (subindo ou descendo) em displays internos e externos de cada elevador. |
| **Atores**       | Usuário, Sistema |
| **Pré-condição** | O elevador está em funcionamento e tem acesso aos dados de andar atual e destino. |
| **Pós-condição** | Os usuários dentro e fora do elevador visualizam corretamente o andar atual e o sentido de movimento do elevador. |
| Fluxo Principal | 1- O elevador inicia o movimento para o próximo andar requisitado. <br>2- O sistema identifica o sentido de movimento (subindo ou descendo) e o andar atual do elevador.<br>3- O display interno do elevador atualiza para exibir o andar atual e os próximos andares de parada. <br> 4- O display externo atualiza para mostrar o sentido de movimento e o andar atual do elevador.<br> 5- O elevador atinge o andar de destino e atualiza as informações dos displays, caso continue em movimento. |
| Fluxo Alternativo |  |
| Fluxo de Exceção |   |

### UC08: Procedimento de Incêndio
| Identificação | UC08 - Procedimento de Incêndio |
| -- | -- |
| **Função**       | Garantir que, em caso de incêndio, todos os elevadores desçam ao térreo e abram as portas automaticamente, para facilitar a evacuação segura. |
| **Atores**       | Sistema, Sensores de Incêndio, Usuários |
| **Pré-condição** | O sistema de detecção de incêndio deve estar funcionando e conectado ao sistema de controle dos elevadores. |
| **Pós-condição** | Todos os elevadores estão parados no térreo com as portas abertas e desativados até o fim da situação de incêndio. |
| Fluxo Principal | 1- O sistema de detecção de incêndio detecta um sinal de incêndio e envia um alerta para o sistema de controle dos elevadores. <br>2- O sistema de controle desativa todas as chamadas e direciona todos os elevadores para o térreo.<br>3- Cada elevador desce ao térreo, ignorando paradas intermediárias. <br> 4- Ao chegar ao térreo, os elevadores abrem automaticamente as portas para permitir a evacuação.<br> 5- Os elevadores permanecem no térreo com as portas abertas e desativados até que o sinal de incêndio seja desativado. |
| Fluxo Alternativo |  |
| Fluxo de Exceção |   |

### UC09: Procedimento de Emergência
| Identificação | UC09 - Procedimento de Emergência |
| -- | -- |
| **Função**       | Garantir que, em situações de emergência, os elevadores se dirijam ao andar mais próximo, abram as portas para permitir a saída dos passageiros e permaneçam parados com as portas fechadas após a evacuação. |
| **Atores**       | Sistema, Sensores de Emergência, Usuários |
| **Pré-condição** | O sistema de detecção de emergência deve estar funcionando e conectado ao sistema de controle dos elevadores. |
| **Pós-condição** | Todos os elevadores estão parados no andar mais próximo, com as portas fechadas após a evacuação, e permanecem desativados até o fim da situação de emergência. |
| Fluxo Principal | 1- O sistema de detecção de emergência identifica uma situação de emergência e envia um alerta para o sistema de controle dos elevadores. <br>2- O sistema de controle desativa todas as chamadas e direciona cada elevador ao andar mais próximo de sua posição atual.<br>3- Cada elevador para no andar mais próximo e abre automaticamente as portas para permitir a saída dos passageiros. <br> 4- Após a evacuação, as portas do elevador se fecham, e o elevador permanece parado e desativado até que o sinal de emergência seja desativado. |
| Fluxo Alternativo |  |
| Fluxo de Exceção |   |


### UC10: Monitorar Carga Máxima
| Identificação | UC10 - Monitorar Carga Máxima |
| -- | -- |
| **Função**       | Monitorar o peso total dentro do elevador e emitir um aviso de sobrecarga, interrompendo a operação até que a carga esteja dentro dos limites de segurança. |
| **Atores**       | Usuário, Sistema |
| **Pré-condição** | O elevador está em funcionamento e com o sensor de carga ativo. |
| **Pós-condição** | A operação do elevador é interrompida em caso de sobrecarga, e o sistema emite um aviso até que a carga esteja adequada. |
| Fluxo Principal | 1- O elevador monitora continuamente o peso total dentro da cabine usando o sensor de carga. <br>2- Se o peso total estiver dentro dos limites, o elevador opera normalmente.<br>3- Caso o peso ultrapasse o limite permitido, o sistema emite um aviso sonoro e visual de sobrecarga. <br> 4- O elevador interrompe a operação e permanece parado até que a carga esteja dentro do limite seguro. <br> 5- Quando o peso estiver novamente dentro dos limites permitidos, o aviso cessa e o elevador retoma a operação normal. |
| Fluxo Alternativo |  |
| Fluxo de Exceção |   |