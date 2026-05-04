#Miniguia de Estudos: Explorando o Linux Ubuntu 26.04 com IA

🔗 Clique aqui para aceder ao meu NotebookLM original: https://notebooklm.google.com/notebook/09af0548-86f7-4e7a-a9da-f0d9bf6990ae
Este repositório contém o projeto prático desenvolvido para o desafio da DIO (Digital Innovation One), utilizando o Google NotebookLM como ferramenta de aprendizagem ativa para explorar, estruturar e resumir conhecimentos sobre o sistema operacional Linux, com foco na versão Ubuntu 26.04.



## 1. Contexto e Objetivos

* A transição para o ambiente Linux pode parecer intimidadora à primeira vista. O objetivo deste caderno temático foi centralizar conteúdos dispersos sobre a instalação, configuração e uso diário do Ubuntu 26.04 LTS.

* Utilizando a Inteligência Artificial do NotebookLM, o propósito foi realizar curadoria de conteúdo, extrair as informações mais relevantes e criar um guia de sobrevivência para iniciantes, transformando horas de vídeos e longos artigos num material de consulta rápida e eficiente.



## 2. Curadoria de Fontes

* Para alimentar o "cérebro" do NotebookLM com informações precisas e evitar alucinações da IA, foram utilizadas 26 fontes no total (mesclando links da web, PDFs e transcrições de vídeos). Abaixo destaco as 5 fontes principais que nortearam este guia:

* Guia de Instalação do Ubuntu [Artigo]: Focado no particionamento e formatação segura.

* Vídeo: Os 40 Comandos Linux Mais Usados: Referência para a construção do guia de terminal.

* Artigo sobre Flavors do Ubuntu: Comparativo de desempenho entre Kubuntu, Lubuntu, etc.

* Melhores Práticas de Segurança para Ubuntu: Foco na configuração de diretórios (como /root).

* Vídeo: Ubuntu 26.04 Lançamentos e Novidades: Foco no Kernel 7.0 e Wayland.



## 3. Engenharia de Prompts e "Cicatrizes"

* Durante a exploração do tema no NotebookLM, o processo de elaboração de prompts passou por iterações para obter as melhores respostas.


* Tentativa 1 (Prompt muito amplo):

"Explique-me tudo sobre as versões do Ubuntu."

Resultado: A IA gerou um texto muito longo e histórico, perdendo o foco prático.

Cicatriz/Aprendizado: A IA precisa de recortes específicos para não se perder na imensidão de dados do Linux.


* Tentativa 2 (Prompt refinado - O que funcionou):

"Quais as principais diferenças de consumo de recursos e interface entre o Kubuntu e o Lubuntu, baseado nas fontes fornecidas?"

Resultado: Resposta direta e aplicável. A IA explicou que o Kubuntu (KDE Plasma) foca em personalização visual exigindo mais máquina, enquanto o Lubuntu (LXQt) é extremamente leve, ideal para reviver hardware antigo.

Prompt de Aprofundamento:

"Como escolher entre a instalação padrão e a completa na hora de formatar?"




## 4. Miniguia de Estudo (Entrega Final)

* Com base nas conversas com a IA e no Vídeo Resumo (Audio Overview) gerado pelo NotebookLM, consolidou-se o seguinte guia:

### Resumos Estruturados do Assunto

* O que é uma versão LTS: Long Term Support. Oferece suporte estendido de atualizações e segurança por 5 a 10 anos, garantindo estabilidade para uso profissional.

* Preparando a Instalação: Para criar a Pen Drive de arranque (bootável), o Rufus é ideal pela velocidade em sistemas únicos, enquanto o Ventoy é a melhor escolha para quem deseja ter múltiplos sistemas operativos na mesma pen drive.

* Novidades Tecnológicas: O salto para o Ubuntu 26.04 traz o Kernel 7.0 e o Wayland como padrão de gestão de janelas, além de cores de destaque dinâmicas que alteram visualmente até os ícones de pastas do sistema.

### Estrutura de Diretórios (A Árvore do Linux):

* /: A raiz de todo o sistema.

* /home: Onde ficam os arquivos pessoais dos utilizadores.

/etc: O coração das configurações do sistema.

* /bin: Onde moram os comandos comuns.

### Sobrevivendo no Terminal:

* Navegação: O terminal é como uma bússola. É possível navegar e explorar todo o sistema sem tocar no rato.

* Monitoramento: Ferramentas como top e free atuam como o "estetoscópio" do sistema, medindo o consumo de memória, enquanto o comando tree desenha a hierarquia visual das pastas.



### Glossário de Conceitos



* UNIX: O "pai" arquitetónico do qual o Linux descende, conhecido pela sua robustez.

* Kernel: O núcleo do sistema operativo, a ponte principal entre o software e o hardware (ex: Kernel 7.0).

* Wayland: O protocolo de servidor de exibição moderno que gere como os gráficos e janelas são desenhados no ecrã.

* Boot: O processo de inicialização do computador. "Dar boot pela pen drive" significa forçar o PC a ler o instalador antes do disco rígido.

* Flavor (Sabor): Variações do Ubuntu que compartilham o mesmo núcleo, mas mudam a "roupa" (interface gráfica) e as aplicações pré-instaladas (ex: Kubuntu, Lubuntu).



## Prompts Reutilizáveis para Revisão

Guarde estes prompts para usar em ferramentas de IA no futuro para relembrar este conteúdo:

* "Atue como um professor de Linux. Dê-me um exercício prático de 3 passos para treinar navegação de pastas via terminal usando comandos base."

* "Baseado na estrutura de diretórios do Linux, onde eu devo procurar se precisar de alterar as configurações de rede de um servidor? Explique o porquê."

* "Crie uma tabela comparativa simples entre os gestores de boot Rufus e Ventoy."


### Projeto desenvolvido para o desafio da DIO - Codifique o seu futuro global.

