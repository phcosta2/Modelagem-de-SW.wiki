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


