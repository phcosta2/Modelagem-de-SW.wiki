### Requisitos Funcionais

| ID   | Requisito Funcional                                           | Descrição                                                                                                                                                                         |
|------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RF01 | Controle centralizado                                         | Todo o controle deve ser realizado a partir de uma sala de comando.|
| RF02 | Autenticação individualizada                                  | O acesso ao sistema de controle deve ser individualizado. O Usuário master pode gerenciar os usuários do sistema de controle, com seu respectivo nível de autorização |
| RF03 | Registro de atividades                                        | Todas as ações de comando de controle devem ser registradas em logs auditáveis.|
| RF04 | Chamada de elevadores via botoeira externa                    | A chamado dos elevadores é feita através de botoeira externa, onde os usuários selecionam o andar desejado. |
| RF05 | Configuração personalizada por unidade                        | Cada unidade da rede possui uma quantidade diferente de elevadores. |
| RF06 | Divisão de andares por elevador em unidades maiores           | Unidades com mais de 20 andares dividem o serviço por elevador. Por exemplo, primeiras 10 andares são atendidos pelos elevadores A e B e os últimos 10 andares, pelos elevadores C e D. Tudo isso deve ser configurável na Sala de Comando   |
| RF07 | Acesso exclusivo a andares VIP                                |Alguns hotéis podem contar com andares VIP, onde o acesso ao andar é permitido exclusivamente através de reconhecimento fácil pela câmera do próprio elevador.|
| RF08 | Display interno do elevador                                   | Cada elevador possui um display interno, indicando o andar em que está e os andares em que vai parar.|
| RF09 | Indicador externo de sentido e andar                          | No lado externo de cada elevador há indicador de sentido (subindo ou descendo) e do andar em que ele está. |
| RF10 | Procedimento de incêndio                                      | Caso seja identificada uma situação de incêndio, todos os elevadores devem imediatamente se direcionar ao térreo e abrir as portas. |
| RF11 | Procedimento de emergência geral                              | Outras emergências o elevador deve se direcionar ao andar mais próximo e parar, abrindo as portas. Assim que todos os passageiros saírem as portas devem ser fechadas e o elevador permanecer parado.|
| RF12 | Controle de carga máxima                                      | Os elevadores devem possuir controle de carga máxima e, caso seja excedida a capacidade máxima de carga, o mesmo deve emitir um aviso e parar a operação até que a situação seja regularizada.|


---

# Tabela de Requisitos Funcionais e Casos de Uso

| Requisito Funcional                                         | Caso de Uso                                | Descrição                                                                                                         |
|-------------------------------------------------------------|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| RF01 - Controle centralizado                                | UC01 - Gerenciar Usuários do Sistema       | O sistema deve permitir o controle centralizado de elevadores a partir da sala de comando, incluindo o gerenciamento de usuários de controle. |
| RF02 - Autenticação individualizada                         | UC02 - Logar no Sistema de Controle        | Acesso individualizado dos usuários controladores, com o usuário master gerenciando permissões.                   |
| RF03 - Registro de atividades                               | UC03 - Registrar Ações de Comando          | Todas as ações no sistema devem ser registradas em logs auditáveis.                                              |
| RF04 - Chamada de elevadores via botoeira externa           | UC04 - Chamar Elevador via Botoeira Externa| Permitir aos usuários chamar o elevador através da botoeira externa e escolher o andar desejado.                  |
| RF05 - Configuração personalizada por unidade               | UC05 - Configurar Elevadores e Andares     | Permitir configuração da quantidade de elevadores e divisão de andares atendidos por cada um nas unidades maiores.|
| RF06 - Divisão de andares por elevador em unidades maiores  | UC05 - Configurar Elevadores e Andares     | Para unidades com mais de 20 andares, o sistema deve permitir configurar quais elevadores atendem quais andares.  |
| RF07 - Acesso exclusivo a andares VIP                       | UC06 - Configurar Acesso VIP               | Configuração de andares VIP com acesso controlado via reconhecimento facial no elevador.                          |
| RF08 - Display interno do elevador                          | UC07 - Indicar Andar e Sentido de Movimento| Cada elevador deve ter um display interno que indica o andar atual e os próximos andares de parada.               |
| RF09 - Indicador externo de sentido e andar                 | UC07 - Indicar Andar e Sentido de Movimento| Cada elevador deve ter um indicador externo mostrando o sentido de movimento (subindo/descendo) e o andar atual.   |
| RF10 - Procedimento de incêndio                             | UC08 - Procedimento de Incêndio            | Em caso de incêndio, todos os elevadores devem descer para o térreo e abrir as portas automaticamente.            |
| RF11 - Procedimento de emergência geral                     | UC09 - Procedimento de Emergência          | Em outras emergências, os elevadores devem ir ao andar mais próximo, abrir as portas e permanecer parados após a saída dos passageiros. |
| RF12 - Controle de carga máxima                             | UC10 - Monitorar Carga Máxima              | Emitir um aviso em caso de sobrecarga e interromper a operação até que a carga esteja dentro dos limites.         |

---

# Explicação das Junções de Requisitos e Casos de Uso

1. **RF05 e RF06 no UC05 - Configurar Elevadores e Andares**: Os requisitos relacionados à configuração de elevadores (quantidade e divisão de andares) foram combinados em um único caso de uso, pois ambos fazem parte da configuração de unidades hoteleiras que têm andares e elevadores variáveis. Agrupar esses requisitos facilita a configuração centralizada, evitando múltiplas interfaces de configuração.

2. **RF08 e RF09 no UC07 - Indicar Andar e Sentido de Movimento**: Os requisitos sobre o display interno e o indicador externo de cada elevador foram combinados, já que ambos os elementos informam o usuário sobre a posição e o movimento do elevador. Isso permite um controle integrado do sistema de exibição e simplifica o desenvolvimento.

Essa combinação de requisitos e casos de uso reduz a complexidade do sistema e facilita o gerenciamento dos requisitos, mantendo a funcionalidade original. 


# Requisitos funcionais não utilizados

| ID   | Requisito Funcional                                           | Descrição                                                                                                                                                                         |
|------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RF13 | Exibição de data/hora do último login                         | O sistema deve exibir a data e hora do último login de cada usuário controlador para controle e segurança.                                                                        |


Motivo: Não há necessidade de exibir a data e hora do último login do usuário, pois essa informação já está registada nos logs de auditoria, desde que haja alguma alteração no sistema. Caso não haja alterações realizadas no sistema não faz sentido exibir data/hora do último login, pois seria redundante.