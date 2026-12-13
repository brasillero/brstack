# Princípios de UI/UX para interfaces com pouco atrito

Pesquisa base para uma futura skill. Não é guia de estilo: não diz como desenhar ou estilizar nada. É um conjunto de conceitos que, levados em conta, deixam uma interface mais fácil de usar, intuitiva e coerente.

Serve em três momentos:

- **Criar:** levar os conceitos em conta ao desenhar fluxos e telas.
- **Avaliar:** olhar uma UX existente por esses conceitos.
- **Corrigir:** detectar e apontar onde a interface foge muito deles e gera atrito.

Itens marcados com *(novo)* foram acrescentados à pesquisa original em 12 de dezembro de 2026. Nos itens originais, os ajustes estão nas notas.

## Base: as duas travessias

*(novo)* Toda interação atravessa duas distâncias, descritas por Don Norman. A **distância de execução** é o esforço para descobrir *como* fazer o que se quer. A **distância de avaliação** é o esforço para entender *o que aconteceu* depois de agir. Atrito é qualquer coisa que alonga uma das duas. As seções 1 a 3 encurtam a execução, a seção 4 encurta a avaliação e a seção 5 diz o que vem primeiro.

## 1. Entender a tela

### Processamento preditivo e Lei de Jakob

O cérebro não interpreta uma tela do zero; ele projeta expectativas baseadas em tudo o que já usou. Como as pessoas passam a maior parte do tempo em outros apps, elas esperam que o seu siga os mesmos padrões. Quando a previsão acerta, o uso acontece no piloto automático. Inove no diferencial do produto, não na navegação básica.

Isso inclui as convenções da plataforma: um app de desktop, de iOS, de Android ou de terminal tem padrões próprios que o usuário já traz.

### Consistência interna *(novo)*

A Lei de Jakob trata da coerência com outros apps; esta trata da coerência dentro do próprio app. O mesmo termo, o mesmo componente e o mesmo comportamento devem significar a mesma coisa em todas as telas. Se "Arquivar" some com o item numa tela e o move para uma pasta em outra, o usuário deixa de confiar na própria previsão e passa a conferir tudo.

Sinais de violação: sinônimos para a mesma ação ("Excluir", "Remover", "Apagar"), o mesmo ícone com funções diferentes, botões primários em posições diferentes em diálogos parecidos.

### Linguagem do usuário *(novo)*

A interface deve falar como quem usa, não como quem construiu. Termos do código, do banco de dados ou da organização interna ("entidade", "registro", "sync job falhou", "erro 500") obrigam o usuário a traduzir. Os rótulos, a ordem das informações e os agrupamentos devem seguir o modelo mental do usuário sobre a tarefa, não a estrutura das tabelas.

### Reconhecimento em vez de recordação

O cérebro é péssimo para puxar informações da memória, mas ótimo para reconhecer o que já está na tela. O usuário nunca deve precisar lembrar de comandos, códigos ou dados de uma tela anterior: todo o contexto necessário para decidir precisa estar visível ali na hora.

Nota: a memória de trabalho segura poucos itens de uma vez. O número "7 ± 2" de Miller é muito citado, mas estudos posteriores (Cowan, 2001) apontam algo perto de 4 blocos. Na prática: não peça para a pessoa carregar informação entre telas.

### Affordance e significantes

Affordance é o que um elemento permite fazer; significante é a pista visual que deixa isso óbvio. Numa tela plana, tudo é vidro: se um botão não tem cara de clicável ou um campo não tem cara de editável, o usuário precisa chutar onde interagir. A função precisa se anunciar sozinha.

O inverso também vale: algo que parece clicável e não é (texto sublinhado que não é link, card com sombra que não abre) gera cliques perdidos.

### Hierarquia visual (Gestalt e Efeito Von Restorff)

O olho escaneia padrões espaciais antes de ler qualquer palavra. A proximidade agrupa automaticamente elementos relacionados (muito melhor do que encher a tela de bordas e divisórias), enquanto o contraste isola a única ação principal que realmente exige atenção naquele passo.

O destaque só funciona se for raro: quando tudo é chamativo, nada se destaca.

## 2. Decidir

### Lei de Tesler (conservação da complexidade)

Todo problema tem uma complexidade mínima que não desaparece; a única escolha é quem lida com ela, o sistema ou o usuário. Simplificar de verdade é absorver esse peso no código (com defaults inteligentes, automação e inferência de dados), e não apenas esconder botões para deixar a tela "limpa".

### Defaults *(novo)*

A maioria das pessoas mantém o valor padrão (efeito default, documentado por Johnson e Goldstein em 2003). Por isso o default é uma decisão de design, não um detalhe: ele deve ser a opção que serve à maioria dos usuários naquele contexto, inferida do que o sistema já sabe (local, histórico, escolha anterior). Default escolhido para beneficiar o produto às custas do usuário, como uma assinatura de newsletter já marcada, é atrito disfarçado e quebra confiança.

### Lei de Hick e divulgação progressiva

Quanto maior o número e a complexidade das opções, maior o tempo e o esforço mental para decidir. O objetivo não é capar recursos, mas mostrar na superfície apenas o essencial para a tarefa atual e revelar o avançado sob demanda.

Nota: a Lei de Hick vale para escolhas entre opções conhecidas. Numa lista longa e desconhecida, o que pesa é a varredura visual, então organização, agrupamento e busca importam mais do que só reduzir a contagem.

### Navegação por intenção (command-first)

Em apps complexos, obrigar quem já sabe o que quer a caçar uma função em submenus é lento. Permitir pular direto para a ação, via paletas de comando (Cmd+K), busca global que executa ações e atalhos consistentes, resolve um limite que apenas simplificar menus não dá conta.

Nota: comando e atalho dependem de memória, o que entra em tensão com reconhecimento em vez de recordação. O comando é um acelerador, nunca o único caminho. A busca deve sugerir enquanto a pessoa digita, tolerar erros de digitação e entender sinônimos, e o menu deve mostrar o atalho ao lado de cada ação para que ele seja aprendido pelo uso.

## 3. Agir

### Lei de Fitts

O tempo para acertar um alvo depende do tamanho e da distância dele. Ações frequentes devem ser grandes e próximas de onde a mão ou o cursor já está; ações destrutivas devem ficar afastadas das frequentes. No desktop, as bordas e os cantos reais da tela funcionam como alvos "infinitos", porque o cursor para neles. Isso não vale para a borda de uma janela ou de uma página dentro do navegador.

Referências de tamanho mínimo: 24 × 24 px CSS no WCAG 2.2 (critério 2.5.8, nível AA). As diretrizes de plataforma pedem mais para toque: 44 × 44 pt na Apple e 48 × 48 dp no Material Design.

### Prevenção de erros (Poka-yoke)

A interface deve impedir entradas inválidas antes do erro acontecer: desabilitar o que não se aplica, restringir o campo ao formato aceito, validar enquanto a pessoa preenche (sem acusar erro antes de ela terminar de digitar).

Priorize ações reversíveis ("Desfazer") em vez de depender só de diálogos de confirmação. Quem confirma a mesma pergunta todo dia passa a clicar "OK" no automático (Jef Raskin, *The Humane Interface*), e a confirmação deixa de proteger.

### Lei de Postel (robustez na entrada) *(novo)*

"Seja liberal no que aceita." Telefone com ou sem espaços, data em formatos comuns, CPF com ou sem pontos, e-mail com espaço sobrando no fim: o sistema normaliza em vez de rejeitar. Cada formato recusado sem necessidade é complexidade empurrada para o usuário (Tesler) e um erro que não precisava existir.

### Saída e controle *(novo)*

O usuário deve conseguir cancelar, voltar ou sair de qualquer fluxo sem perder o que já fez e sem ficar preso. Sinais de violação: modal sem forma óbvia de fechar, wizard em que "Voltar" apaga os dados preenchidos, processo longo sem botão de cancelar, botão "voltar" do navegador ou do sistema que quebra o app.

### Atrito intencional *(novo)*

O objetivo é remover atrito *desnecessário*, não todo atrito. Ações irreversíveis ou de alto impacto (apagar dados sem lixeira, mover dinheiro, mudar permissões, publicar para muita gente) merecem uma pausa proporcional: digitar o nome do recurso, revisar um resumo antes de confirmar. Quanto mais rara e grave a ação, mais atrito ela aguenta.

O limite ético: atrito nunca deve trabalhar contra o usuário. Cancelar uma assinatura mais difícil que assinar, "não, eu não quero economizar" no botão de recusa e opções escondidas para negar consentimento são padrões enganosos (*deceptive patterns*) e contam como violação grave.

### Design situacional (acessibilidade como velocidade)

Escopo: só entra quando o usuário pede trabalho de acessibilidade explicitamente. Na maioria dos casos, as bibliotecas de UI e os controles nativos já cuidam disso; confie na ferramenta e não adicione complexidade só para supostamente corrigir acessibilidade.

Trate limitações de contexto, como usar o app com uma mão só, sob sol forte, sem áudio ou operando tudo pelo teclado, como parte central do design. Foco visível, contraste real e boa navegação por teclado não são apenas inclusão; deixam o produto mais rápido e confortável até para usuários avançados.

O modelo de Inclusive Design da Microsoft resume: uma limitação pode ser permanente (um braço), temporária (braço quebrado) ou situacional (segurando um bebê). Projetar para a permanente resolve as outras duas. O WCAG 2.2 é o piso verificável: contraste mínimo de 4,5:1 para texto comum (1.4.3), foco visível (2.4.7), o elemento com foco não pode ficar totalmente encoberto por outro conteúdo, como um cabeçalho fixo (2.4.11) e tudo operável por teclado (2.1.1).

## 4. Receber resposta

### Visibilidade do status e tempo de resposta

A interface deve sempre deixar claro o que está acontecendo. A referência mais usada são os três limites de Nielsen (baseados em Miller, 1968, e Card et al., 1991):

- **Até 0,1 s:** parece instantâneo; basta mostrar o resultado.
- **Até 1 s:** o fluxo de pensamento continua, mas a pessoa percebe a espera e perde a sensação de manipular os dados diretamente.
- **Até 10 s:** limite para manter a atenção. Acima disso, mostre progresso com estimativa e deixe a pessoa fazer outra coisa enquanto espera.

O Limiar de Doherty (Doherty e Thadhani, IBM, 1982) chega a uma conclusão parecida pelo lado da produtividade: ela sobe muito quando o sistema responde em menos de ~400 ms, porque nem pessoa nem máquina ficam esperando. É uma meta, não um ponto em que "o raciocínio quebra".

Quando o sistema não consegue responder nesse tempo, o feedback precisa ser imediato, mostrar claramente o que está acontecendo e aparecer onde o olho do usuário já está focado. Recursos comuns: interface otimista (mostra o resultado esperado e reverte se falhar), esqueleto da tela no lugar de um spinner genérico e indicador de progresso perto do botão que disparou a ação.

### Recuperação de erro *(novo)*

Prevenção não elimina todo erro. Quando um acontece, a mensagem deve dizer em linguagem do usuário o que houve e como resolver, aparecer junto do campo ou da ação que falhou e preservar tudo o que a pessoa já fez. "Algo deu errado" sem saída, formulário que apaga os campos após um erro do servidor e código técnico como única explicação são violações.

### Continuidade e salvamento implícito

As pessoas alternam entre abas, dispositivos e conexões instáveis o tempo todo. O padrão moderno é resiliência de estado: salvar rascunhos automaticamente, preservar filtros e posição da tela, e lidar com quedas de conexão em segundo plano sem nunca fazer o usuário perder trabalho.

Nota: salvamento implícito precisa ser visível ("Salvo há 2 s", "Offline, sincroniza quando voltar"). Sem isso, a pessoa não confia e procura um botão de salvar que não existe.

### Estados vazios e primeiro uso *(novo)*

Toda lista, painel ou busca tem um estado sem dados, e ele costuma ser a primeira coisa que um usuário novo vê. Uma tela em branco não diz se está carregando, se deu erro ou se simplesmente não há nada ainda. O estado vazio deve explicar o que vai aparecer ali e oferecer a próxima ação ("Nenhum projeto ainda. Criar projeto"). Uma busca sem resultado deve sugerir como ampliar a busca.

### Design para sistemas probabilísticos (UX de IA e automação)

Diferente de software determinístico, sistemas que sugerem, classificam ou geram conteúdo vão errar às vezes. O foco aqui é calibrar confiança: deixar explícito quando algo é uma sugestão ou estimativa, mostrar de onde veio a informação e garantir que corrigir o resultado seja muito mais rápido do que fazer do zero.

As diretrizes de interação humano-IA da Microsoft (Amershi et al., CHI 2019) e o People + AI Guidebook do Google acrescentam: deixar claro o que o sistema consegue e não consegue fazer, permitir dispensar ou desfazer uma ação automática com facilidade, explicar por que ele fez o que fez quando houver dúvida, e não interromper a pessoa na hora errada.

## 5. Prioridade e limites

### Utilidade antes da estética

O valor real do produto está na solução prática que ele entrega. Garanta primeiro que o fluxo principal resolva o problema sem atrito; estética e polimento visual entram para dar clareza e confiança, nunca para mascarar uma funcionalidade quebrada.

*(novo)* O efeito estética-usabilidade (Kurosu e Kashimura, 1995) explica o risco: interfaces bonitas parecem mais fáceis de usar e fazem as pessoas perdoarem problemas. Isso ajuda o produto, mas também esconde falhas em testes e em revisões. Uma tela bonita não prova que o fluxo funciona.

### Regra do pico-final *(novo)*

As pessoas julgam uma experiência principalmente pelo momento mais intenso e pelo final, não pela média (Kahneman). Na prática, o polimento rende mais em dois lugares: no momento crítico do fluxo (pagar, enviar, publicar) e no final dele (confirmação clara do que aconteceu e do próximo passo). Um fluxo bom que termina numa tela confusa é lembrado como ruim.

### Validação real (testes práticos e dados)

Quem constrói o produto sofre de "cegueira do criador": tudo parece óbvio para quem fez. Observar usuários reais usando a aplicação sem interferência revela onde o fluxo realmente trava, enquanto métricas reais confirmam se o comportamento se repete em escala e substituem achismo por evidência.

Nota: testes pequenos e repetidos rendem mais que um teste grande. Nielsen mostrou que cerca de 5 usuários por rodada encontram a maior parte dos problemas de usabilidade de um fluxo; o ganho vem de corrigir e testar de novo. Pedir para a pessoa pensar em voz alta durante o uso mostra *por que* ela travou, não só onde.

## Tensões entre princípios *(novo)*

Os conceitos às vezes puxam para lados opostos. Nenhum ganha sempre; a decisão depende do contexto.

- **Jakob × diferencial:** siga convenções na navegação básica e inove só onde está o valor do produto.
- **Navegação por intenção × reconhecimento:** comando acelera quem já sabe, mas o caminho visível precisa continuar existindo para quem não sabe.
- **Divulgação progressiva × descoberta:** o que está escondido pode nunca ser encontrado. Esconder não é simplificar (Tesler); o recurso avançado precisa de um ponto de entrada visível.
- **Fluidez × atrito intencional:** confirmação e pausa só onde a ação é rara, grave e irreversível. Em todo o resto, prefira desfazer.
- **Consistência interna × convenções da plataforma:** em navegação e gestos básicos, a plataforma costuma ganhar; no vocabulário e nos componentes do produto, a consistência interna ganha.
- **Salvamento implícito × controle:** salvar sozinho exige status visível e histórico ou desfazer, para a pessoa não sentir que perdeu o controle do que foi gravado.

## Notas para transformar em skill

Decisões tomadas com o autor em 12 de dezembro de 2026:

- A skill cobre criar, avaliar e corrigir. Não é guia de estilo.
- Escrever a skill em inglês, como as outras do repositório.
- Cada conceito vira: a regra em uma ou duas frases, sinais de violação e correção típica.
- Ao avaliar, apontar só violações claras, citando o conceito e a evidência na tela ou no código. Nada de crítica por gosto pessoal.
- Severidade, seguindo "utilidade antes da estética": (1) bloqueia o fluxo principal ou perde trabalho do usuário (barreira de acessibilidade também, mas só quando o usuário pediu trabalho de acessibilidade); (2) confunde, atrasa ou induz erro; (3) polimento.
- Acessibilidade é opt-in: o agente confia na plataforma e na biblioteca de UI e só investiga, aponta ou altera acessibilidade quando o usuário pede explicitamente (decisão de 13 de dezembro de 2026).
- Toda avaliação do agente é heurística, porque ele não observa usuários reais. Quando houver dúvida de verdade, ele sugere um teste concreto em vez de afirmar.
- Os números (400 ms, 24 px, 4,5:1) são referências, não regras absolutas; a skill deve dizer de onde vêm.
- As tensões acima devem aparecer na skill, para o agente não aplicar um princípio cegamente contra outro.

## Referências

Links conferidos em 12 de dezembro de 2026.

- Don Norman, *The Design of Everyday Things*, edição revista, 2013 (affordances, significantes, distâncias de execução e avaliação).
- Jakob Nielsen, [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/) (Nielsen Norman Group).
- Jakob Nielsen, [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/).
- Jakob Nielsen, [End of Web Design](https://www.nngroup.com/articles/end-of-web-design/) (origem da Lei de Jakob, 2000).
- Jakob Nielsen, [Why You Only Need to Test with 5 Users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/).
- Nielsen Norman Group, [Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/) e [The Aesthetic-Usability Effect](https://www.nngroup.com/articles/aesthetic-usability-effect/).
- Jon Yablonski, [Laws of UX](https://lawsofux.com/) (Jakob, Tesler, Hick, Fitts, Postel, Von Restorff, [Doherty](https://lawsofux.com/doherty-threshold/), pico-final).
- W. J. Doherty e A. J. Thadhani, [*The Economic Value of Rapid Response Time*](https://archive.computerhistory.org/resources/access/text/2024/03/102751398-05-01-acc.pdf), IBM, 1982.
- Paul Fitts, *The information capacity of the human motor system in controlling the amplitude of movement*, 1954.
- W. E. Hick, *On the rate of gain of information*, 1952; R. Hyman, 1953.
- Nelson Cowan, *The magical number 4 in short-term memory*, Behavioral and Brain Sciences, 2001.
- E. J. Johnson e D. Goldstein, *Do Defaults Save Lives?*, Science, 2003.
- Jef Raskin, *The Humane Interface*, 2000.
- M. Kurosu e K. Kashimura, *Apparent usability vs. inherent usability*, CHI 1995.
- W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).
- Microsoft, [Inclusive Design](https://inclusive.microsoft.design/).
- S. Amershi et al., [Guidelines for Human-AI Interaction](https://doi.org/10.1145/3290605.3300233), CHI 2019.
- Google PAIR, [People + AI Guidebook](https://pair.withgoogle.com/guidebook/).
- Harry Brignull, [Deceptive Patterns](https://www.deceptive.design/).
