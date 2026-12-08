# Relatório — Trabalho 3: Git e GitHub no Robocode

- **Disciplina:** ICO7862 — Introdução à Computação (2025-2), IFSC
- **Professor:** Diego da Silva de Medeiros
- **Equipe:** Bernardo Zinder, Felipe Meneghel e Guilherme Schosek
- **Robô:** SuvacoDoSaci 1.0
- **Repositório:** https://github.com/schosek/RoboCode-IFSC

> Conforme orientação do professor, este relatório foi elaborado com o apoio de uma ferramenta de inteligência artificial, a partir do histórico do repositório e do código escrito pela equipe.

---

## 1. Introdução

O **Robocode** é um jogo de programação em que cada participante escreve, em Java, o comportamento de um tanque de guerra virtual. Durante a batalha, ninguém controla o tanque: tudo o que ele faz (andar, girar o radar, mirar e atirar) é decidido pelo código, que reage a eventos como "avistei um inimigo", "fui atingido" ou "bati na parede". Por isso o Robocode é uma forma prática de aprender lógica de programação, orientação a objetos e programação orientada a eventos.

O objetivo da atividade foi desenvolver um robô em equipe usando o **Git** para o controle de versão e o **GitHub** para hospedar o código e organizar a colaboração.

O controle de versão é uma das bases do desenvolvimento de software. Ele registra cada alteração (quem fez, quando e por quê), permite voltar a uma versão anterior quando algo quebra e deixa várias pessoas trabalharem ao mesmo tempo sem apagar o trabalho umas das outras. Na nossa equipe isso foi central: cada integrante desenvolveu a sua própria versão do robô em paralelo, e o Git guardou as três.

## 2. Objetivos da Atividade

- Programar um robô competitivo em Java usando a classe `AdvancedRobot` do Robocode.
- Aprender os conceitos básicos do Git: repositório, commit, branch, merge e histórico.
- Usar o GitHub para hospedar o código e trabalhar em equipe.
- Explorar estratégias de combate diferentes, com cada integrante criando a sua própria versão do robô.
- Comparar as versões e reunir as melhores partes de cada uma em um robô final.
- Desenvolver o trabalho em equipe: dividir tarefas, comparar soluções e decidir em conjunto.

## 3. Descrição da Atividade

### 3.1 Estratégia da equipe: desenvolvimento em paralelo

Em vez de dividir o robô em partes (um faz o radar, outro a mira, outro o movimento), a equipe decidiu que **cada integrante criaria a sua própria versão completa do robô**. Assim, todos passariam por todas as etapas da programação e a equipe teria três estratégias diferentes para comparar. O plano era, depois, reunir as melhores partes de cada versão em um robô final.

Cada versão ficou em uma linha de desenvolvimento separada no Git:

| Integrante | Onde a versão foi desenvolvida | Robô |
|---|---|---|
| Guilherme Schosek | branch `main` | SuvacoDoSaci (versão oficial) |
| Felipe Meneghel | branch `ajustes-felipe` | SuvacoDoSaci (versão do Felipe) |
| Bernardo Zinder | branch `branch_do_cabrita` | Curupira |

Na reta final, em 05/11, a `main` foi organizada com a versão do Guilherme, que foi empacotada como o robô oficial da equipe (`SuvacoDoSaci.SuvacoDoSaci_1.0.jar`, enviado em 06/11). As versões do Felipe e do Bernardo continuam registradas nas suas branches.

A unificação das melhores partes não chegou a ser feita até a entrega do robô. A seção 5 compara as três versões e mostra o que o robô unificado aproveitaria de cada uma. A seção 4.4 explica como essa unificação seria feita com pull requests.

### 3.2 O processo de programação: as três versões

Cada integrante desenvolveu a sua versão de forma independente, com uma estratégia própria:

**SuvacoDoSaci, versão do Guilherme (`main`, versão oficial)**

- Patrulha a arena andando 100 px para frente e para trás enquanto gira o canhão e o radar em 360°.
- Ao avistar um inimigo, trava o radar nele, vira o corpo em sua direção e avança até ficar a cerca de 100 px.
- Atira com força 3 a menos de 150 px e com força 1 nas outras distâncias, sempre com o canhão frio e a mira quase alinhada.
- Se passar mais de 8 turnos sem ver ninguém, volta a patrulhar.
- Ao levar um tiro, vira de lado e se desloca. Ao bater na parede, recua e gira. Ao colidir com outro robô, mira, atira com força 3 e recua.

**SuvacoDoSaci, versão do Felipe (`ajustes-felipe`)**, construída em 4 commits entre 19/10 e 05/11:

- Vai até o canto mais próximo e percorre a arena junto às paredes, virando 90° em cada canto ("movimento em cubo").
- O radar gira sem parar e, ao encontrar o inimigo, trava nele com uma pequena margem extra para não perdê-lo.
- A força do tiro depende da distância: `400 / distância`, limitada entre 1 e 3, ou seja, mais forte quanto mais perto.
- Usa mira preditiva: calcula onde o inimigo vai estar quando a bala chegar, sem mirar fora da arena.
- Tem esquiva: quando a energia do inimigo cai entre 0,1 e 3,0, é sinal de que ele atirou, e o robô inverte o sentido na hora.

**Curupira, versão do Bernardo (`branch_do_cabrita`)**

- Usa movimento circular (*strafing*): fica sempre perpendicular ao inimigo e se aproxima em espiral, o que o torna difícil de acertar.
- Trava o radar no alvo com uma varredura um pouco mais larga (fator 1,9).
- Mira direto no inimigo, com força do tiro `400 / distância`, até no máximo 3.
- Inverte o sentido ao bater em uma parede ou em outro robô.

### 3.3 Uso do Git e contribuição de cada integrante

O repositório foi criado pelo Guilherme no GitHub em 28/09/2026. Os três integrantes enviaram commits para o mesmo repositório, cada um na sua linha de desenvolvimento:

| Integrante | Commits (antes deste relatório) | O que fez |
|---|---|---|
| Guilherme Schosek | 7 | Criou o repositório e enviou o código-base. Desenvolveu a versão oficial na `main`, melhorou o README, reorganizou os arquivos e enviou o robô empacotado (`.jar`). |
| Felipe Meneghel | 4 | Desenvolveu a sua versão na branch `ajustes-felipe`, com um commit para cada etapa: movimento pelas paredes, radar, mira e força do tiro, e esquiva. |
| Bernardo Zinder | 3 | Escreveu o README (2 commits) e desenvolveu o robô Curupira na branch `branch_do_cabrita`. |

### 3.4 Colaboração e uso do GitHub

O GitHub foi o ponto de encontro do trabalho. Cada integrante enviava a sua versão para o repositório (`git push`), e o código de todos ficava visível para a equipe. Durante o trabalho, o README apresentava o robô e explicava como executá-lo. Na entrega, ele passou a conter este relatório. Parte das alterações finais foi feita direto pelo site do GitHub, como mostram as mensagens automáticas `Add files via upload` e `Delete src directory`.

## 4. Estrutura do Git Utilizada

### 4.1 Repositório

O repositório `RoboCode-IFSC` foi criado no GitHub com um primeiro commit contendo o README. No início, o código ficava na pasta `src/src/`. Em 05/11 a estrutura foi simplificada: a pasta `src` foi removida e o código do robô passou a ficar na raiz.

Conteúdo da branch `main`:

| Arquivo | Descrição |
|---|---|
| `SuvacoDoSaci.java` | Código-fonte do robô oficial |
| `SuvacoDoSaci.SuvacoDoSaci_1.0.jar` | Robô empacotado pelo Robocode 1.12.0, com o código-fonte incluído |
| `README.md` | Este relatório (página inicial do repositório), com as instruções de execução na seção 7.4 |
| `imagens/` | Capturas de tela usadas nos anexos |

### 4.2 Branches

| Branch | Propósito | Commits próprios |
|---|---|---|
| `main` | Branch principal, com a versão oficial do robô e a documentação | 9 (antes deste relatório) |
| `ajustes-felipe` | Versão do Felipe. Saiu da `main` em 09/10 | 4 |
| `branch_do_cabrita` | Versão do Bernardo (Curupira). Saiu da `main` em 30/10 | 1 |

A equipe não usou uma branch `develop`. Em um fluxo mais completo, a `main` guarda apenas versões estáveis, a `develop` reúne o trabalho em andamento e cada nova funcionalidade nasce em uma branch de *feature*, que volta para a `develop` quando fica pronta. No nosso caso, as branches individuais fizeram o papel de branches de feature, mas não voltaram para a `main`.

Histórico de branches (`git log --all --oneline --graph`, antes do commit deste relatório):

```
* c600989 Add files via upload
* 3d765bc Add files via upload
* f86e97c Delete src directory
* f3494c6 Melhoria Readme 2.0
| * 33d76a6 feat: adiciona o robo Curupira com estrategia de strafing   <- branch_do_cabrita
|/
* 08e22fb Aprimorando o Robo
| * b114c52 toques finos                                                <- ajustes-felipe
| * c0571c3 Adicionando contreole de dano e movimentacão da arma
| * 2edf86b atualização do radar com travamento de mira
| * 97bee13 feat: Movimento em cubo (anti-clisao)
|/
* c54251a Melhoria readme
* 33dcf12 Acresentando readme no repositorio
* 7cf7497 Adicionando o código base do robô ao github.
* 94b4646 Initial commit                                                <- main
```

### 4.3 Commits

Um commit é uma "foto" do projeto em um determinado momento, acompanhada de uma mensagem que explica o que mudou. Commits pequenos e frequentes contam a história do código: mostram como o robô evoluiu e ajudam a descobrir em que momento um erro apareceu.

Antes deste relatório, o repositório tinha **14 commits**, feitos entre 28/09 e 06/11/2026.

**Boas práticas que aparecem no histórico:**

- **Commits por etapa:** o Felipe construiu a sua versão em 4 commits, cada um com uma parte nova (movimento, radar, mira e esquiva). Assim dá para ver a evolução do robô passo a passo.
- **Mensagem com descrição:** o commit `Aprimorando o Robo` (Guilherme) tem um título curto e, no corpo, uma descrição completa do novo comportamento: patrulha, perseguição, tiro conforme a distância e volta à busca após 8 turnos.
- **Padrão Conventional Commits:** `feat: Movimento em cubo (anti-clisao)` (Felipe) e `feat: adiciona o robo Curupira com estrategia de strafing` (Bernardo) começam com o tipo da alteração (`feat:` indica nova funcionalidade).

**O que pode melhorar:** algumas mensagens não dizem o que mudou. Olhando o histórico depois, percebemos que elas poderiam ser mais claras:

| Mensagem usada | Mensagem mais clara |
|---|---|
| `toques finos` | `feat: adiciona esquiva pela queda de energia do inimigo` |
| `Add files via upload` (05/11) | `refactor: move SuvacoDoSaci.java para a raiz` |
| `Add files via upload` (06/11) | `build: adiciona o robô empacotado (.jar)` |

### 4.4 Pull Requests

Um **pull request (PR)** é um pedido, feito no GitHub, para juntar as alterações de uma branch em outra. O PR mostra todas as diferenças entre as duas branches, permite que os colegas revisem e comentem o código antes da integração, avisa quando há conflitos e registra quem aprovou e quando o merge aconteceu.

**Neste trabalho, a equipe não usou pull requests.** Os commits da `main` foram feitos direto nela, e as branches `ajustes-felipe` e `branch_do_cabrita` não foram integradas. Por isso o histórico não tem nenhum commit de merge.

Uma simulação local dos merges, feita na elaboração deste relatório sem alterar o repositório no GitHub, mostra por que a unificação não seria automática:

- **`ajustes-felipe` → `main`:** o Git junta sem conflito, porque o arquivo do Felipe está em outra pasta (`src/`). Mas o resultado teria dois robôs diferentes no repositório (`SuvacoDoSaci.java` na raiz e `src/SuvacoDoSaci.java`), além de um arquivo compilado `.class`.
- **`branch_do_cabrita` → `main`:** o Git percebe que o arquivo `src/src/SuvacoDoSaci.java` foi movido para a raiz em 05/11 e aplica nele as mudanças do Bernardo. Ou seja, a versão oficial seria substituída pelo Curupira. Além disso, aparece um conflito por causa do arquivo `.class`.

Ou seja: **o merge junta arquivos, não ideias.** Como cada versão reescreveu o robô inteiro, juntar as melhores partes exige escrever o código unificado à mão. Com pull requests, isso seria feito assim:

1. Criar uma branch `unificacao` a partir da `main`.
2. Nela, reescrever `SuvacoDoSaci.java` juntando as partes escolhidas (seção 5.2), com um commit para cada parte trazida. Exemplo: `feat: adiciona mira preditiva da versão do Felipe`.
3. Abrir um PR de `unificacao` para `main`. Os três integrantes revisam o código no GitHub, testam o robô no Robocode e aprovam.
4. Fazer o merge do PR e gerar um novo `.jar` (versão 2.0).

## 5. Resultados e Aprendizados

### 5.1 Resultados

- **Programação:** a equipe produziu três robôs completos, com estratégias diferentes. O SuvacoDoSaci 1.0 foi empacotado como robô oficial. Em uma batalha de 10 rodadas contra os robôs de exemplo SpinBot, Walls e Tracker, ele ficou em **1º lugar**, com 2811 pontos (36% do total), e foi o robô que mais causou dano com tiros (Figuras 1 e 2).
- **Colaboração:** os três integrantes contribuíram com código no mesmo repositório, em 14 commits ao longo de cerca de seis semanas.
- **Unificação:** o objetivo de reunir as melhores partes em um robô final não foi concluído até a entrega do robô. As três versões, porém, estão preservadas no Git e podem ser unificadas a qualquer momento, como descrito na seção 4.4.

### 5.2 Comparação das versões

Comparando o código das três versões, estas são as melhores soluções para cada parte do robô. Juntas, elas formariam o robô unificado da equipe:

| Parte do robô | Melhor solução entre as três | Versão |
|---|---|---|
| Laço principal | Comandos `set...` com `execute()` a cada turno: corpo, canhão e radar agem ao mesmo tempo, sem travar o robô | Guilherme |
| Busca | Volta a patrulhar quando perde o inimigo por mais de 8 turnos | Guilherme |
| Movimento | Movimento circular perpendicular ao inimigo, difícil de acertar | Bernardo |
| Esquiva | Inverte o sentido quando a energia do inimigo cai, ou seja, quando ele atira | Felipe |
| Força do tiro | `400 / distância`, entre 1 e 3: forte de perto, econômico de longe | Felipe |
| Mira | Mira preditiva, na posição futura do inimigo | Felipe |
| Radar | Travamento no alvo com margem extra para não perdê-lo (as três versões já fazem isso) | Todas |

### 5.3 Desafios e aprendizados

| Desafio | O que aprendemos |
|---|---|
| As três versões ficaram separadas até o fim, e a unificação não aconteceu antes da entrega. | Branches que ficam muito tempo separadas se distanciam da `main` e ficam difíceis de juntar. O melhor é integrar cedo e aos poucos, com pull requests pequenos. |
| Cada versão reescreveu o robô inteiro, no mesmo arquivo e nos mesmos métodos. | O desenvolvimento em paralelo funciona melhor quando cada pessoa trabalha em uma parte diferente do código (movimento, mira, radar), em métodos separados. Assim, juntar o trabalho fica muito mais simples. |
| A estrutura de pastas mudou no meio do caminho (`src/src/` para a raiz), e arquivos compilados (`.class`) foram enviados nas branches. | A estrutura do repositório deve ser definida logo no começo, e um arquivo `.gitignore` evita versionar arquivos gerados pela compilação. |
| Algumas mensagens de commit não explicam o que mudou. | A mensagem é o que torna o histórico útil. Um padrão como o Conventional Commits (`feat:`, `fix:`, `docs:`) deixa claro o tipo e o conteúdo de cada alteração. |

### 5.4 Habilidades desenvolvidas

- Programação orientada a eventos em Java (`onScannedRobot`, `onHitByBullet`, `onHitWall`, `onHitRobot`).
- Uso de trigonometria (seno, cosseno e `atan2`) para mirar e se movimentar.
- Comandos do Git: `clone`, `add`, `commit`, `push`, `pull`, `branch` e `checkout`.
- Uso do GitHub: repositório compartilhado, branches, README e envio de arquivos pelo site.
- Trabalho em equipe: comparar soluções diferentes e avaliar o que cada uma tem de melhor.

## 6. Conclusão

A estratégia de desenvolvimento em paralelo funcionou para explorar ideias: cada integrante escreveu um robô completo, com uma estratégia própria, e o Git guardou as três versões lado a lado, sem que uma apagasse a outra. Ao final, a equipe entregou o SuvacoDoSaci 1.0 como robô oficial.

O passo que faltou foi a integração. A principal lição da atividade é que criar branches é a parte fácil: trazê-las de volta exige planejamento, integração frequente e revisão, que é exatamente o papel dos pull requests. A simulação dos merges mostrou, na prática, que o Git junta arquivos, mas não junta ideias. Essa parte depende da equipe.

Em projetos futuros, levaremos essas lições: dividir o trabalho por partes do código, integrar cedo com pull requests pequenos, revisar o código dos colegas antes do merge e escrever mensagens de commit claras.

## 7. Anexos

### 7.1 O robô em ação

![SuvacoDoSaci em batalha](imagens/batalha.png)

*Figura 1 — SuvacoDoSaci atacando o Tracker de perto, em batalha contra os robôs de exemplo SpinBot, Walls e Tracker.*

![Resultado da batalha](imagens/resultado.png)

*Figura 2 — Resultado da batalha de 10 rodadas: o SuvacoDoSaci ficou em 1º lugar.*

### 7.2 O repositório no GitHub

![Branches do repositório](imagens/branches.png)

*Figura 3 — Branches do repositório no GitHub: a `main` e as branches das versões do Felipe (4 commits à frente da `main`) e do Bernardo (1 commit à frente), sem pull requests abertos.*

![Commits da main](imagens/commits.png)

*Figura 4 — Commits da branch `main` no GitHub.*

### 7.3 Histórico completo de commits

| Data | Commit | Autor | Branch | Mensagem |
|---|---|---|---|---|
| 28/09 | `94b4646` | Guilherme | `main` | Initial commit |
| 01/10 | `7cf7497` | Guilherme | `main` | Adicionando o código base do robô ao github. |
| 09/10 | `33dcf12` | Bernardo | `main` | Acresentando readme no repositorio |
| 09/10 | `c54251a` | Bernardo | `main` | Melhoria readme |
| 19/10 | `97bee13` | Felipe | `ajustes-felipe` | feat: Movimento em cubo (anti-clisao) |
| 30/10 | `08e22fb` | Guilherme | `main` | Aprimorando o Robo |
| 02/11 | `2edf86b` | Felipe | `ajustes-felipe` | atualização do radar com travamento de mira |
| 03/11 | `c0571c3` | Felipe | `ajustes-felipe` | Adicionando contreole de dano e movimentacão da arma |
| 05/11 | `b114c52` | Felipe | `ajustes-felipe` | toques finos |
| 05/11 | `33d76a6` | Bernardo | `branch_do_cabrita` | feat: adiciona o robo Curupira com estrategia de strafing |
| 05/11 | `f3494c6` | Guilherme | `main` | Melhoria Readme 2.0 |
| 05/11 | `f86e97c` | Guilherme | `main` | Delete src directory |
| 05/11 | `3d765bc` | Guilherme | `main` | Add files via upload |
| 06/11 | `c600989` | Guilherme | `main` | Add files via upload |

### 7.4 Como executar o robô

1. Instale o Java e o [Robocode](https://robocode.sourceforge.io/).
2. Copie o arquivo `SuvacoDoSaci.SuvacoDoSaci_1.0.jar` para a pasta `robots` da instalação do Robocode.
3. No Robocode, abra `Battle > New`, adicione o robô `SuvacoDoSaci.SuvacoDoSaci` e os adversários e clique em `Start Battle`.

### 7.5 Referências

- Robocode: https://robocode.sourceforge.io/
- RoboWiki: https://robowiki.net/
- Documentação do Git: https://git-scm.com/doc
- Conventional Commits: https://www.conventionalcommits.org/pt-br/
