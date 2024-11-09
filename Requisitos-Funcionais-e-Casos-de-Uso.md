### Requisitos Funcionais

| ID   | Requisito Funcional                                           | Descrição                                                                                                                                                                         |
|------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RF01 | Controle centralizado                                         | O sistema deve permitir o controle de todos os elevadores a partir de uma sala de comando centralizada.                                                                            |
| RF02 | Autenticação individualizada                                  | O sistema deve garantir que o acesso seja individualizado, com o usuário master podendo gerenciar usuários e seus níveis de autorização.                                          |
| RF03 | Registro de atividades                                        | Todas as ações de comando no sistema devem ser registradas em logs auditáveis para fins de auditoria e segurança.                                                                 |
| RF04 | Chamada de elevadores via botoeira externa                    | O sistema deve permitir que os usuários chamem o elevador de uma botoeira externa, onde selecionam o andar desejado.                                                               |
| RF05 | Configuração personalizada por unidade                        | O sistema deve suportar diferentes quantidades de elevadores e andares em cada unidade da rede de hotéis.                                                                          |
| RF06 | Divisão de andares por elevador em unidades maiores           | Para unidades com mais de 20 andares, o sistema deve permitir a configuração da divisão de andares atendidos por cada elevador.                                                   |
| RF07 | Acesso exclusivo a andares VIP                                | Deve ser possível configurar andares VIP para que o acesso seja feito apenas por reconhecimento facial na câmera do elevador.                                                     |
| RF08 | Display interno do elevador                                   | Cada elevador deve ter um display que indica o andar atual e os próximos andares de parada.                                                                                       |
| RF09 | Indicador externo de sentido e andar                          | Cada elevador deve ter um indicador externo mostrando o sentido de movimento (subindo/descendo) e o andar atual.                                                                  |
| RF10 | Procedimento de incêndio                                      | Em caso de incêndio, todos os elevadores devem descer para o térreo e abrir as portas.                                                                                            |
| RF11 | Procedimento de emergência geral                              | Em outras emergências, os elevadores devem ir ao andar mais próximo, abrir as portas, e permanecer parados com as portas fechadas após a saída dos passageiros.                   |
| RF12 | Controle de carga máxima                                      | O sistema deve monitorar a carga dos elevadores, emitir um aviso em caso de sobrecarga, e suspender a operação até que a situação seja normalizada.                               |
| RF13 | Exibição de data/hora do último login                         | O sistema deve exibir a data e hora do último login de cada usuário controlador para controle e segurança.                                                                        |

---

# Tabela de Requisitos Funcionais e Casos de Uso

| Requisito Funcional                                         | Caso de Uso                                | Descrição                                                                                                         |
|-------------------------------------------------------------|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| RF01 - Controle centralizado                                | UC01 - Gerenciar Usuários do Sistema       | O sistema deve permitir o controle centralizado de elevadores a partir da sala de comando, incluindo o gerenciamento de usuários de controle. |
| RF02 - Autenticação individualizada                         | UC02 - Logar no Sistema de Controle        | Acesso individualizado dos usuários controladores, com o usuário master gerenciando permissões.                   |
| RF03 - Registro de atividades                               | UC03 - Registrar Ações de Comando          | Todas as ações no sistema devem ser registradas em logs auditáveis.                                              |
| RF04 - Chamada de elevadores via botoeira externa           | UC06 - Chamar Elevador via Botoeira Externa| Permitir aos usuários chamar o elevador através da botoeira externa e escolher o andar desejado.                  |
| RF05 - Configuração personalizada por unidade               | UC04 - Configurar Elevadores e Andares     | Permitir configuração da quantidade de elevadores e divisão de andares atendidos por cada um nas unidades maiores.|
| RF06 - Divisão de andares por elevador em unidades maiores  | UC04 - Configurar Elevadores e Andares     | Para unidades com mais de 20 andares, o sistema deve permitir configurar quais elevadores atendem quais andares.  |
| RF07 - Acesso exclusivo a andares VIP                       | UC05 - Configurar Acesso VIP               | Configuração de andares VIP com acesso controlado via reconhecimento facial no elevador.                          |
| RF08 - Display interno do elevador                          | UC07 - Indicar Andar e Sentido de Movimento| Cada elevador deve ter um display interno que indica o andar atual e os próximos andares de parada.               |
| RF09 - Indicador externo de sentido e andar                 | UC07 - Indicar Andar e Sentido de Movimento| Cada elevador deve ter um indicador externo mostrando o sentido de movimento (subindo/descendo) e o andar atual.   |
| RF10 - Procedimento de incêndio                             | UC08 - Procedimento de Incêndio            | Em caso de incêndio, todos os elevadores devem descer para o térreo e abrir as portas automaticamente.            |
| RF11 - Procedimento de emergência geral                     | UC09 - Procedimento de Emergência          | Em outras emergências, os elevadores devem ir ao andar mais próximo, abrir as portas e permanecer parados após a saída dos passageiros. |
| RF12 - Controle de carga máxima                             | UC10 - Monitorar Carga Máxima              | Emitir um aviso em caso de sobrecarga e interromper a operação até que a carga esteja dentro dos limites.         |
| RF13 - Exibição de data/hora do último login                | UC11 - Exibir Data/Hora do Último Login    | Exibir a data e hora do último login de cada usuário controlador para fins de auditoria e segurança.              |

---

# Explicação das Junções de Requisitos e Casos de Uso

1. **RF05 e RF06 no UC04 - Configurar Elevadores e Andares**: Os requisitos relacionados à configuração de elevadores (quantidade e divisão de andares) foram combinados em um único caso de uso, pois ambos fazem parte da configuração de unidades hoteleiras que têm andares e elevadores variáveis. Agrupar esses requisitos facilita a configuração centralizada, evitando múltiplas interfaces de configuração.

2. **RF08 e RF09 no UC07 - Indicar Andar e Sentido de Movimento**: Os requisitos sobre o display interno e o indicador externo de cada elevador foram combinados, já que ambos os elementos informam o usuário sobre a posição e o movimento do elevador. Isso permite um controle integrado do sistema de exibição e simplifica o desenvolvimento.

Essa combinação de requisitos e casos de uso reduz a complexidade do sistema e facilita o gerenciamento dos requisitos, mantendo a funcionalidade original. 


