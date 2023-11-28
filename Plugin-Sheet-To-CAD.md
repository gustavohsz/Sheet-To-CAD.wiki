## RESUMO

O presente trabalho aborda a otimização do processo de elaboração de esquemas unifilares, uma representação simplificada de sistemas elétricos, por meio da implementação de um plugin em softwares do tipo CAD. Em comparação com a abordagem convencional, na qual o projetista inicialmente estabelece as cargas em um quadro específico e, posteriormente, realiza a transcrição manual para um desenho, a integração entre o quadro projetado e o software CAD possibilitou a automação eficiente da representação gráfica do esquema unifilar. Este trabalho visa tornar mais eficientes as tarefas cotidianas em projetos elétricos de instalações prediais e industriais.

### RESUME

_The present work addresses the optimization of the single-line diagram creation process, a simplified representation of electrical systems, through the implementation of a plugin in CAD software. In comparison with the conventional approach, where the designer initially establishes the loads in a specific panel and subsequently manually transcribes them into a drawing, the integration between the designed panel and CAD software enabled the efficient automation of the graphical representation of the single-line diagram. This work aims to make everyday tasks in electrical projects for building and industrial installations more efficient._

## INTRODUÇÃO

A automação, segundo Billings (1997, p. 18), "é o processo que controla uma função ou tarefa sem intervenção humana". A principal vantagem da automação é o ganho de tempo e produtividade, juntamente com a redução de erros humanos devido à repetibilidade das tarefas. Em se tratando de projetos elétricos, a automação visa aumentar a eficiência na concepção de projetos, além de mitigar erros e reduzir os riscos relacionados à energia elétrica.

Um esquema unifilar é uma representação gráfica simplificada de um sistema elétrico, que mostra de forma clara e concisa a conexão entre os componentes principais, como disjuntores, cabos, dispositivos de proteção diferencial residual (DR), dispositivos de proteção contra surtos (DPS), cargas e etc. É importante por razões de documentação, segurança, manutenção, conformidade regulatória e padronização.

Em um processo convencional, o projetista determina as cargas de um quadro, geralmente em uma planilha e, na sequência, esses dados são transcritos manualmente, tanto na forma de um desenho como em dados técnicos de especificação dos componentes, para um esquema unifilar/multifilar.

Este resumo expandido apresenta os resultados desenvolvido durante a disciplina de Projeto Integrador III do curso de Engenharia Elétrica do IFSC Câmpus Itajaí, um protótipo de um plugin para softwares de desenho CAD desenvolvido com o objetivo de automatizar o processo de criação de esquemas unifilares, tornando mais eficientes as tarefas cotidianas em projetos elétricos de instalações prediais e industriais.

## METODOLOGIA

Inicialmente foi desenvolvido um modelo padrão de quadro de cargas em uma planilha do Microsoft Excel. Este modelo possui todas as informações necessárias para a automação do esquema unifilar, como número de circuitos, descrição, carga nominal, distribuição de fases, proteção do circuito e etc. Este modelo é preenchido manualmente por um projetista, conforme demonstrado na figura 1. Para garantir a integridade da informação, foram adotados mecanismos de validação dos dados entrada fornecidos pelo usuário, prevenindo eventuais erros de preenchimento da planilha.

**Figura 01** - Quadro de cargas padrão

![image](https://github.com/gustavohsz/PI3-AutoCAD/assets/95059305/ec575d52-f87e-47e1-a5b5-95c8142acc15)

Na sequência, foi realizada a codificação do plugin. De um modo geral, fabricantes de software disponibilizam APIs (Application Programming Interface), que são bibliotecas que permitem acessar funções específicas do software, o que possibilita desenvolver novas aplicações para o software. Por questões de conveniência, foi utilizada a linguagem de programação C# juntamente com o ambiente de desenvolvimento Visual Studio.

Para acessar as informações da planilha de cargas, foi utilizada a biblioteca _**Microsoft.Office.Core.**_ Inicialmente, dado o caminho do arquivo da planilha no computador, a planilha é aberta. Todas as linhas preenchidas da planilha são lidas, processadas e armazenadas temporariamente em variáveis.

Para desenhar no arquivo CAD, foram utilizadas as bibliotecas _**accoremgd**_, _**acdbmgd**_ e _**acmgd**_. Em posse das informações contidas no quadro de cargas, blocos previamente desenhados são carregados de acordo com cada tipo de componente (disjuntor, DR, DPS, etc). Para cada componente, é realizada sua inserção indicando o ponto inicial. Como o modelo unifilar é um desenho padronizado, ou seja, os componentes têm o mesmo espaçamento, todos os circuitos seguem o mesmo posicionamento, bastando inserir o componente conforme a sequência contida no quadro de cargas.

## RESULTADOS E DISCUSSÃO

