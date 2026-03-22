# **Caderno temático sobre Cibersegurança OT**
## Repositório criado para bootcamp Acelere sua aprendizagem com IA


### Lista das fontes de pesquisa utilizadas:
 + https://www.cyberark.com/what-is/ot-cybersecurity/
 + https://www.ibm.com/br-pt/think/topics/ot-security
 + https://vemprapuc.pucminas.br/cyber-seguranca-para-automacao-industrial-online
 + https://novared.com.br/ciberseguranca-ot-principios-cisa-iec-62443-e-resiliencia/


### Lista das fontes de vídeos utilizadas:
+ https://www.youtube.com/watch?v=UsxEf3sIT-E
+ https://www.youtube.com/watch?v=JkU4sMTcqV4
+ https://www.youtube.com/watch?v=JkU4sMTcqV4
+ https://www.youtube.com/watch?v=d0f9KNh37_U


## Engenharia de Prompts
 #### O que é Cibersegurança OT e quais premissas estão baseadas esta especialidade? 
  _A Cibersegurança em Tecnologia Operacional (OT) refere-se ao conjunto de práticas e tecnologias destinadas a proteger e manter a integridade, segurança e disponibilidade de sistemas que gerenciam operações industriais e infraestruturas críticas
 Diferente da TI tradicional, que foca no processamento de dados, a OT lida com o controle e monitoramento direto de máquinas e processos físicos em setores como energia, manufatura, saúde e transporte_

 #### Quais são os maiores desafios para cibersegurança OT?
A cibersegurança em Tecnologia Operacional (OT) enfrenta desafios únicos e complexos, pois lida com sistemas que controlam processos físicos onde falhas podem resultar em impactos catastróficos para a vida humana, o meio ambiente e a economia

Os maiores desafios detalhados nas fontes incluem:
1. Falta de Visibilidade e o "Alicerce Invisível"
A falha na visibilidade é apontada como a raiz de muitos incidentes
. É impossível proteger o que não se vê, e muitas empresas operam sem um inventário contínuo e preciso de seus ativos, versões de firmware e conexões
. Além disso, o fenômeno da "Shadow OT" — dispositivos como modems 4G de fornecedores ou ativos IIoT que entram na rede sem o conhecimento da equipe de segurança — expande silenciosamente a superfície de ataque
.
2. Sistemas Legados e Restrições de Manutenção
Diferente da TI, onde o ciclo de atualização é de 3 a 5 anos, em OT os ativos são feitos para durar 20, 30 ou até 40 anos
.
Sistemas Obsoletos: É comum encontrar sistemas operando em Windows XP, 7 ou NT, que não possuem mais suporte ou segurança nativa
.
Dificuldade de Atualização (Patching): Atualizar um sistema pode invalidar certificações de fabricantes ou causar incompatibilidades que paralisam um processo multimilionário
. Além disso, a alta disponibilidade (operação 24/7) impede que sistemas sejam retirados de linha para manutenção fora de janelas raríssimas
.
3. Convergência TI-OT e o Fim do "Air Gap"
O antigo isolamento físico das redes industriais (air gap) tornou-se um mito na era da Indústria 4.0
.
Conectividade Indesejada: Redes que se acreditam isoladas muitas vezes possuem pontos de entrada invisíveis, como notebooks de manutenção, pen drives, ou até equipamentos como catracas e máquinas de venda automática conectados simultaneamente às redes externa e operativa
.
Movimento Lateral: Ataques que começam no ambiente de TI (via phishing ou ransomware) podem se propagar lateralmente para a rede de OT devido a segmentações mal configuradas
.
4. Prioridades Invertidas e Requisitos de Resposta
Enquanto a TI foca na confidencialidade dos dados, a OT prioriza a disponibilidade e a integridade
.
Tempo Crítico: Em alguns processos industriais, o tempo de resposta deve ser quase instantâneo (1 milissegundo ou menos), o que torna intolerável qualquer atraso ou instabilidade (jitter) causados por ferramentas de segurança tradicionais
.
HCE (Saúde, Segurança e Meio Ambiente): A maior preocupação é o impacto físico; um ataque pode causar explosões em caldeiras, sequestro de saneamento básico ou falhas em equipamentos hospitalares, colocando vidas em risco direto
.
5. Protocolos Inseguros por Design
Muitos protocolos industriais (como Modbus, DNP3 e Profinet) foram criados há décadas para facilitar a comunicação, mas sem criptografia, autenticação ou autorização nativa
. Isso permite que atacantes, uma vez dentro da rede, interceptem ou modifiquem comandos de controle com relativa facilidade
.
6. Desafios Culturais e de Mão de Obra
Mindsets Conflitantes: Existe frequentemente um atrito entre as equipes de TI (focadas em segurança e dados) e de Engenharia/Operação (focadas em produção e disponibilidade)
.
Falta de Treinamento: Muitas vezes, os operadores não possuem capacitação em cibersegurança, resultando em práticas de risco como o uso de senhas padrões ou compartilhadas e o uso indiscriminado de dispositivos removíveis
.
7. Ameaças Avançadas e Ransomware
O setor de infraestrutura crítica tornou-se um alvo lucrativo para cibercriminosos e agentes de estados-nação
. O ransomware é uma ameaça crescente, pois a pressão para retomar a produção essencial (como energia ou água) aumenta a probabilidade de pagamento de extorsões, cujos valores no setor industrial costumam ser significativamente mais altos do que em outros setores 
.
 

## Mini guia de Estudo
 _As fontes apresentadas abordam a cibersegurança em Tecnologia Operacional (OT), destacando a proteção de infraestruturas críticas e sistemas industriais contra ameaças digitais crescentes. Os textos enfatizam a importância de normas internacionais, como a IEC 62443, e diretrizes de órgãos como a CISA para garantir a resiliência e a continuidade dos processos físicos. Um ponto central discutido é a convergência entre TI e OT, que amplia a superfície de ataque ao integrar redes corporativas com dispositivos de controle de fábrica. Para mitigar riscos, os autores recomendam estratégias fundamentadas na visibilidade total de ativos, segmentação de rede e gestão rigorosa de identidades e acessos. Além disso, as fontes mencionam oportunidades de capacitação profissional e o papel de tecnologias emergentes, como a inteligência artificial, na defesa de setores vitais como energia e manufatura._
### Glossário 
+ Air Gap: Refere-se ao isolamento físico histórico das redes industriais em relação às redes de TI e à internet
. Com a convergência digital, esse modelo é hoje considerado insustentável ou muitas vezes um "mito" devido à conectividade oculta
+ CPS (Cyber-Physical Systems / Sistemas Ciberfísicos): Sistemas onde ativos físicos são monitorados, controlados ou integrados por tecnologias digitais
. A segurança desses sistemas foca na proteção da conexão entre o mundo digital e a operação física
+ Convergência TI/OT: A integração cada vez maior entre o ambiente corporativo (TI) e o industrial (OT), impulsionada pela Indústria 4.0, permitindo análise de dados em tempo real, mas expandindo a superfície de ataque
+ DCS (Distributed Control System): Sistemas de controle distribuído utilizados para gerenciar processos industriais complexos e contínuos
+ Disponibilidade (Availability): O pilar mais crítico na OT
. Refere-se à garantia de que o sistema e a planta permaneçam operacionais continuamente, já que paradas podem causar impactos sociais e econômicos severos
 + HCE (Health, Safety, and Environment): Sigla para Saúde, Segurança e Meio Ambiente
. É a premissa de que falhas em OT podem resultar em danos físicos reais, como explosões, desastres ambientais ou perda de vidas humanas

+ IEC 62443: Norma internacional de referência para a segurança de redes e sistemas em automação industrial
. Ela orienta práticas como a criação de zonas e condutos para segmentação segura

+ IIoT (Industrial Internet of Things): Rede de dispositivos e sensores interconectados em ambientes industriais que permitem coleta avançada de dados e manutenção preditiva

+ Inventário de Ativos: O mapeamento contínuo de todo o hardware, software e firmware de uma rede
. É considerado o "alicerce invisível" da segurança, pois não se pode proteger o que não se vê

+ PLC (Programmable Logic Controller / CLP): Hardware de controle industrial usado para automatizar processos específicos na planta
. Mesmo que não esteja na internet, sua parada interrompe a produção

+ SCADA (Supervisory Control and Data Acquisition): Sistemas de supervisão que coletam dados de campo e permitem o controle de processos industriais em larga escala

+ Shadow OT: Dispositivos que entram na rede industrial sem o conhecimento da equipe de segurança, como modems 4G de fornecedores ou ativos legados esquecidos

+ Sistemas Legados (Legacy Systems): Equipamentos ou softwares antigos (ex: Windows XP ou 7) que permanecem em operação por décadas devido ao longo ciclo de vida dos ativos industriais (20 a 40 anos)

+ Tecnologia Operacional (OT): Hardware e software dedicados a monitorar e controlar dispositivos físicos, processos e eventos em setores como manufatura, energia e transporte

+ Tríade CIA Invertida: Enquanto na TI a prioridade é a Confidencialidade (C-I-A), na OT a ordem é invertida para priorizar a Disponibilidade, seguida pela Integridade e, por último, a Confidencialidade (A-I-C)

+ Zero Trust (ZTA/ZTNA): Estratégia de segurança que assume que nenhum usuário ou dispositivo é confiável por padrão, exigindo verificação contínua e acesso restrito apenas ao necessário

+ Zonas e Condutos: Conceitos da IEC 62443 que agrupam ativos com requisitos de segurança similares (zonas) e controlam/inspecionam as comunicações entre essas zonas (condutos)

