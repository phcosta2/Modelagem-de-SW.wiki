# Métrica dos Casos de Uso

| Identificação                    | Descrição                                                                                                 | Peso Ator | Peso Use Case | Complexidade | Fator | Horas |
|----------------------------------|-----------------------------------------------------------------------------------------------------------|-----------|---------------|--------------|-------|-------|
| UC01 - Gerenciar Usuários do Sistema | Permitir ao usuário master adicionar, editar e remover usuários, e gerenciar níveis de autorização.      | 2         | 3             | 4            | 24    | 48    |
| UC02 - Logar no Sistema de Controle   | Permitir login individualizado dos usuários controladores, registrando data/hora do último acesso.       | 1         | 3             | 3            | 9     | 18    |
| UC03 - Registrar Ações de Comando     | Registrar todas as ações de comando realizadas no sistema em logs auditáveis para auditoria.            | 2         | 3             | 4            | 24    | 48    |
| UC04 - Configurar Elevadores e Andares| Configurar elevadores e divisão de andares nas unidades, especialmente para unidades maiores.           | 2         | 2             | 5            | 20    | 40    |
| UC05 - Configurar Acesso VIP          | Configurar andares VIP com acesso exclusivo via reconhecimento facial pela câmera do elevador.           | 3         | 2             | 4            | 24    | 48    |
| UC06 - Chamar Elevador via Botoeira Externa | Permitir que os usuários chamem o elevador e selecionem o andar desejado pela botoeira externa.        | 1         | 2             | 2            | 4     | 8     |
| UC07 - Indicar Andar e Sentido de Movimento | Mostrar o andar atual e o sentido do elevador (subindo/descendo) no indicador interno e externo.       | 1         | 2             | 3            | 6     | 12    |
| UC08 - Procedimento de Incêndio       | Em caso de incêndio, todos os elevadores devem descer para o térreo e abrir as portas automaticamente.   | 3         | 3             | 5            | 45    | 90    |
| UC09 - Procedimento de Emergência      | Em outras emergências, os elevadores vão ao andar mais próximo, abrem as portas, e permanecem parados. | 3         | 3             | 5            | 45    | 90    |
| UC10 - Monitorar Carga Máxima          | Emitir um aviso em caso de sobrecarga e suspender operação até a carga ser normalizada.                | 2         | 3             | 3            | 18    | 36    |
| UC11 - Exibir Data/Hora do Último Login | Exibir a data e hora do último login de cada usuário controlador.                                       | 1         | 1             | 1            | 1     | 2     |
| **Total**                           |                                                                                                           |         |               |              | **220** | **440** |
---

### Explicação dos Pesos e Cálculo das Horas

1. **Peso do Ator**: Classifica os atores envolvidos:
   - **1** - Envolve apenas o usuário.
   - **2** - Envolve o usuário e/ou um sistema alternativo.
   - **3** - Envolve o usuário, sistemas de segurança e auditoria.

2. **Peso do Caso de Uso**: Classifica o impacto do caso de uso:
   - **1** - Funções não críticas para o usuário.
   - **2** - Funções importantes para a experiência do

3.  **Complexidade**: Complexidade para elaborar um sistema que segue esse caso de uso:
   - **1** - pouquíssima complexidade
   - **2** - baixa complexidade
   - **3** - média complexidade
   - **4** - grande complexidade
   - **5** - alta complexidade
  
