Título: Plugin para AutoCAD: Automação para esquemas de diagramas unifilares com base em um quadro de cargas

Aluno(s): Gustavo Henrique Silva Zanetti

Orientador/Colaboração: Prof. Dr. Sergio Augusto Bitencourt Petrovcic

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

Para executar o plugin, é necessário executar o comando _**netload**_ dentro do software Autodesk AutoCAD e selecionar a biblioteca do plugin desenvolvido. Na sequência, ainda no software Autodesk AutoCAD, digitar o comando _**exceltoautocad**_ para iniciar sua execução. O usuário é então apresentado a uma tela inicial pra inserir os dados preliminares para poder inserir o desenho, conforme a figura 2 demonstra, indicando o caminho do arquivo, escolher o ponto de inserção e preencher os dados gerais: tensão fase-fase, alimentação e eletroduto da alimentação.

**Figura 02** - Formulário inicial

![image](https://github.com/gustavohsz/PI3-AutoCAD/assets/95059305/3f55fb93-06bc-4d4a-ab8d-75e7ff764342)

Caso o usuário tente pular algum passo ou coloque alguma informação tratada como errônea pelo programa, ele será apresentado para uma mensagem de aviso e com o campo incorreto sendo destacado, conforme a figura 3 demonstra.

**Figura 03** - Demonstração mensagem de erro.

![image](https://github.com/gustavohsz/PI3-AutoCAD/assets/95059305/44a10466-4520-493b-9a36-04693791a483)

Após preenchido o formulário inicial, o usuário pode inserir o desenho no espaço de modelagem, caso nenhum erro ocorra, o desenho é inserido, conforme 
demonstra a figura 4.

**Figura 04** - Esquema unifilar desenhado pelo plugin

![image](https://github.com/gustavohsz/PI3-AutoCAD/assets/95059305/650b9d52-a11f-4b67-898f-179a295a0511)

Na figura 5, é possível observar o esquema unifilar modelo utilizado para esse projeto, contendo todas as indicações e posições de elementos, além de dados técnicos pertinentes de acordo com as informações contidas no quadro de cargas.

**Figura 05** - Esquema unifilar modelo.

![image](https://github.com/gustavohsz/PI3-AutoCAD/assets/95059305/2a2cbcc4-6b9c-4cab-8bbb-4f1daeccca87)

Além dessas opções, o usuário também conta com algumas opções de personalização disponível, sendo elas, escala, nome das layers, tipo de texto e tamanho da fonte. Para poder configurar o desenho o usuário deve digitar o comando configetc, onde será apresentado a um novo formulário, conforme demonstra a figura 06.

**Figura 06** - Janela de configurações

![image](https://github.com/gustavohsz/PI3-AutoCAD/assets/95059305/841fa143-07a6-4f16-93cb-0968d644ebb7)

Pretende-se futuramente expandir as funcionalidades do plugin, permitindo a leitura de planilhas locais do LibreOffice Calc e planilhas online do Google Drive, a geração de esquemas unifilares em outros softwares de desenho CAD (como GstarCAD e ZWCAD) e também implementar pequenas automações para geração de pranchas e a melhoria contínua do plugin.

## CONCLUSÃO

O emprego deste plugin oferece claramente duas vantagens significativas. Em primeiro lugar, destaca-se a economia de tempo, uma vez que a criação manual de um esquema unifilar, da maneira convencional, pode demandar várias horas, dependendo do tamanho do
quadro de cargas. A segunda vantagem está relacionada à mitigação de erros na transferência da informação do quadro de cargas para o esquema unifilar. Portanto, pode-se concluir que o presente projeto atingiu resultados satisfatórios.

## DEMONSTRAÇÃO

https://ifscedubr-my.sharepoint.com/:v:/g/personal/gustavo_hsz_aluno_ifsc_edu_br/EWeM9GpkJCNNiPKj3uzxABABN2gBzP2zmoazbBdclBihjw?e=f67FOb

## REFERÊNCIAS

BILLINGS, C. E. Aviation Automation: The Search
for a Human-Centered Approach. Mahwah:
Lawrence Erlbaum Associates, Inc, 1997.

ABNT. NBR 5410 Instalações elétricas de baixa tensão.
2008. ed. Rio de Janeiro: [s.n.], 2004.

Understand the AutoCAD Object Hierarchy (.NET).
Disponível em:
<https://help.autodesk.com/view/OARX/2023/ENU/?guid=
GUID-7E64FDE7-C818-4566-ADF8-C40D50D91E32>.
Acesso em: 23 jul. 2023.

SIMONXJX. How to automate Microsoft Excel from
Microsoft Visual C#.NET - Office. Disponível em:
<https://learn.microsoft.com/en-us/previousversions/
office/troubleshoot/office-developer/automateexcel-
from-visual-c>. Acesso em: 23 jul. 2023.

