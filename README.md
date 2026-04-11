# Moneyball

**Desenvolvedor:** Lucas Warmling (lucas.warmling@catolicasc.edu.br)  
**Status:** Prototipagem

Este projeto consiste no desenvolvimento do jogo **Moneyball**, um simulador em 2D criado utilizando a Godot Engine.

---

## Visão Geral

Moneyball é um simulador de gestão esportiva e narrativa ramificada. O jogador assume o papel de um Analista de Dados com a missão de reestruturar um clube de futebol tradicional que se encontra afundado em dívidas. 

Utilizando um sistema de cartas de decisões binárias (estilo *Reigns*), o jogador deve implementar uma cultura puramente estatística para salvar o time ao longo de uma temporada de 38 semanas. Cada escolha é crucial e exige o equilíbrio constante entre quatro pilares principais:

* **Orçamento:** As finanças do clube.
* **Diretoria:** A pressão e as expectativas dos executivos.
* **Vestiário:** O moral e o entrosamento dos jogadores.
* **Torcida:** A fúria ou o apoio dos fãs do clube.

### Ficha Técnica
* **Gênero:** Estratégia, Gerenciamento de Recursos, Narrativa Interativa / Cartas
* **Público-Alvo:** Jogadores a partir de 14 anos interessados em gestão esportiva, análise de dados e mecânicas de tomada de decisão rápida que geram consequências a longo prazo.
* **Plataformas:** PC

---

## Tecnologias Utilizadas

* **Engine:** Godot Engine
* **Linguagem:** GDScript
* **Controle de Versão:** Git
* **Repositório:** GitHub

---

## Requisitos Prévios

Antes de executar o projeto, certifique-se de possuir instalado:

* Godot Engine (versão recomendada: LTS)
* Git (opcional, para clonar o repositório)

---

## Configuração do Ambiente

Clone o repositório do projeto:

```bash
git clone [https://github.com/seu-usuario/Moneyball.git](https://github.com/seu-usuario/Moneyball.git)
Após clonar o projeto, abra a pasta no Godot Engine através da opção Import Project.

Estrutura do Projeto
Plaintext
objects/       # Objetos, prefabs e nós instanciáveis do jogo
resources/     # Recursos de dados personalizados (Resource) e assets diversos
scenes/        # Cenas principais do jogo (UI, Cartas, Menus, Níveis)
scripts/       # Scripts responsáveis pela lógica do jogo (GDScript)
project.godot  # Arquivo principal de configuração do projeto na Godot
Executando o Projeto
Abra a Godot Engine.

Importe o projeto da pasta recém-clonada selecionando o arquivo project.godot.

Selecione a cena principal.

Execute o projeto através do botão Run.

Colaboração
Este projeto é desenvolvido de forma colaborativa. Commits e alterações podem passar por revisão antes de serem integrados ao projeto principal.

Licença
Este projeto está licenciado sob a Licença MIT - consulte o arquivo LICENSE para mais detalhes.