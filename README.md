As part of this project, I set out to thoroughly study the MITRE ATT&CK Framework and its related initiatives (CAR, ENGAGE, D3FEND, AEP). The project was focused on practical research of adversarial Tactics, Techniques, and Procedures (TTPs), as well as understanding how this knowledge can be applied to organizational defense.

Project Objective

My main goal was to get familiar with MITRE’s tools, learn to navigate their ecosystem, and demonstrate through a real-world example how ATT&CK can connect adversary tactics with defensive measures and detection opportunities.

Research Process

Exploring the Core Frameworks
I started by analyzing ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) and related initiatives:

CAR (Cyber Analytics Repository) — a database of analytics for attack detection;
ENGAGE — methodology for planning and executing adversary engagement operations;
D3FEND — a knowledge graph of defensive techniques;
AEP (Adversary Emulation Plans) — detailed adversary emulation scenarios.

This overview helped me understand how different MITRE projects are interconnected and mutually reinforcing.

Hands-On Work with the ATT&CK Matrix
I investigated techniques under Initial Access → Phishing (T1566). While doing so, I studied:

Tactics (the attacker’s objective),
Techniques (how the objective is achieved),
Procedures (specific implementations).

In the “Mitigations” section, I found practical measures, with the key one against phishing being User Training — educating employees to identify social engineering attempts.

APT Groups and Associated Tools
I analyzed the group Axiom (G0001), which has leveraged spear-phishing. Key findings:

Associated groups include Group 72;
Related malware: Hikit, used for late-stage persistence and exfiltration;
Overlaps identified with Winnti Group.

Application to the Aviation Sector
I modeled a scenario as a security analyst in the aviation sector during a migration to the cloud.

I identified APT33 as a group active since 2013, specifically targeting aviation.
A critical concern is the technique Cloud Accounts (T1078.004), which impacts Azure AD, Google Workspace, IaaS, Office 365, and SaaS.
The associated tool is Ruler, used for cloud account compromise.
Mitigation includes Multi-factor Authentication (MFA), including SMS-based options.
Key Takeaways

This project demonstrated that MITRE ATT&CK and its ecosystem of frameworks provide an invaluable knowledge base that benefits not only Blue Team analysts but also Red Teamers, Purple Teams, and SOC managers.

Main outcomes:

I gained experience in quickly identifying techniques, their IDs, mitigations, data sources, and examples.
I learned how to analyze APT group activity and align it with specific industries and infrastructures (e.g., aviation + cloud).
I recognized the added value of MITRE’s extended projects (CAR, ENGAGE, D3FEND, AEP) in bridging the perspectives of attackers and defenders.

Moving forward, I plan to continue this type of research, expanding into the development of custom analytics and threat modeling tailored to specific organizational contexts.

*******************************************************************************************************************************************************************************************************************

Como parte deste projeto, defini o objetivo de estudar em profundidade o MITRE ATT&CK Framework e suas iniciativas relacionadas (CAR, ENGAGE, D3FEND, AEP). O foco foi realizar uma pesquisa prática sobre Táticas, Técnicas e Procedimentos (TTPs) utilizados por adversários, além de compreender como esse conhecimento pode ser aplicado na defesa das organizações.

Objetivo do Projeto

Meu principal objetivo foi familiarizar-me com as ferramentas da MITRE, aprender a navegar em seu ecossistema e demonstrar, por meio de um exemplo prático, como o ATT&CK conecta táticas de ataque com medidas defensivas e oportunidades de detecção.

Processo de Pesquisa

Exploração dos Frameworks Principais
Iniciei analisando o ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) e iniciativas relacionadas:

CAR (Cyber Analytics Repository) — base de dados de análises para detecção de ataques;
ENGAGE — metodologia para planejar e executar operações de engajamento com adversários;
D3FEND — grafo de conhecimento sobre técnicas defensivas;
AEP (Adversary Emulation Plans) — planos detalhados de emulação de ameaças.

Essa visão geral permitiu compreender como os diferentes projetos da MITRE se interconectam e se complementam.

Trabalho Prático com a ATT&CK Matrix
Investiguei técnicas na categoria Initial Access → Phishing (T1566). Nesse processo, estudei:

Táticas (objetivo do adversário),
Técnicas (como o objetivo é alcançado),
Procedimentos (implementações específicas).

Na seção “Mitigations”, identifiquei medidas práticas, sendo a principal contra phishing o Treinamento de Usuários — capacitar funcionários a reconhecer ataques de engenharia social.

Grupos APT e Ferramentas Associadas
Analisei o grupo Axiom (G0001), conhecido por usar spear-phishing. Os principais achados foram:

Grupo associado: Group 72;
Malware relacionado: Hikit, usado para persistência em estágios avançados e exfiltração;
Sobreposição parcial com o Winnti Group.

Aplicação ao Setor de Aviação
Modelei um cenário como analista de segurança no setor de aviação durante a migração para a nuvem.

Identifiquei o APT33 como grupo ativo desde 2013, com foco específico em aviação.
A técnica crítica foi Cloud Accounts (T1078.004), que afeta Azure AD, Google Workspace, IaaS, Office 365 e SaaS.
Ferramenta associada: Ruler, usada em compromissos de contas em nuvem.
Mitigação recomendada: Autenticação Multifator (MFA), incluindo opções via SMS.
Conclusões

Este projeto demonstrou que o MITRE ATT&CK e seu ecossistema de frameworks fornecem uma base de conhecimento extremamente valiosa, útil não apenas para equipes Blue Team, mas também para Red Teams, Purple Teams e gestores de SOC.

Principais resultados:

Desenvolvi habilidade em identificar rapidamente técnicas, seus IDs, mitigações, fontes de dados e exemplos práticos.
Aprendi a analisar a atividade de grupos APT e relacioná-la a setores e infraestruturas específicos (ex.: aviação + nuvem).
Reconheci o valor agregado dos projetos estendidos da MITRE (CAR, ENGAGE, D3FEND, AEP), que aproximam as perspectivas de ataque e defesa.

Pretendo dar continuidade a esse tipo de pesquisa, ampliando a aplicação prática desses conhecimentos — desde o desenvolvimento de análises próprias até a modelagem de ameaças voltadas a contextos organizacionais específicos.
