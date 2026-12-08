# Termos de viagem no hexmap

As definições seguem o [documento de exploração de Stormwreck](../portfolio/docs/stormwreck/exploration-system.md), que descreve os três conceitos e dá exemplos de como eles se relacionam.

| Termo | Definição | Exemplo de Stormwreck |
| --- | --- | --- |
| **Environmental Hazard** · Perigo ambiental | Condição natural, mágica ou causada por alguém que ameaça a segurança, a saúde ou a sobrevivência de quem passa pela área. A condição define a que risco a expedição está exposta durante a travessia. | Gases vulcânicos tóxicos saem do chão e se espalham pela região. |
| **Travel Event** · Evento de viagem | Desafio concreto que surge durante o percurso. Pode estar associado a um hexágono fixo ou ser gerado aleatoriamente. Pode envolver um teste de uma atividade que o grupo já realiza durante a viagem. | Uma nuvem densa de gás se desloca na direção da expedição e ameaça envolvê-la. A emboscada de um predador também é um evento de viagem. |
| **Environmental Hazard Activity** · Atividade para lidar com um perigo ambiental | Ação que um ou mais membros da expedição declaram durante a travessia para evitar automaticamente o efeito negativo do perigo. A referência chama essas ações de *Environmental Activities*. Em Avernus, qualquer teste ligado à atividade é resolvido no evento de viagem que o pedir. | Declarar *Fumarole Navigation* protege da exposição habitual aos gases. Uma nuvem avançando sobre a rota pode exigir um teste no evento de viagem. |

Na ficha de uma área, o **perigo** responde a “a que estamos expostos?”. Durante a viagem, o **evento** responde a “o que aconteceu agora?”. A **atividade** responde a “o que os personagens podem fazer a respeito?”. Uma área com gases pode exigir atenção durante toda a travessia, mesmo numa vigília em que nenhuma nuvem densa cruza a rota.

## Atributos de um Environmental Hazard

| Atributo | O que registrar |
| --- | --- |
| **Nome** | Um título curto para identificar o perigo no mapa ou no Journal. Exemplo: *Área de tempestade de meteoros*. |
| **Tipo** | **Estático** ou **dinâmico**. Para um perigo estático, indique na descrição o ponto ou a área fixa do mapa. Para um dinâmico, registre a condição de surgimento, a área em que pode ocorrer e o que o encerra. |
| **Descrição** | Uma descrição breve do fenômeno, com pelo menos um sinal que a expedição possa perceber pela visão, audição ou outro sentido. Exemplo: rastros de fogo riscam o horizonte e clarões iluminam o chão onde os meteoros caem. |
| **Atividades que anulam o perigo** | Uma ou mais atividades capazes de evitar os efeitos negativos. Indique a modalidade de viagem a que cada uma se aplica, como a pé ou em veículo terrestre, voador ou naval. Especifique quem precisa agir, se a ação de uma pessoa protege o grupo e se várias pessoas precisam realizar atividades em paralelo, iguais ou diferentes. |
| **Efeito negativo do perigo** | O que acontece com quem fica exposto sem a proteção das atividades previstas para a travessia. |

**Regra de resolução.** Basta que os membros exigidos declarem as atividades aplicáveis à modalidade de viagem, incluindo as que precisam ocorrer em paralelo. O efeito negativo do EH é evitado automaticamente. Qualquer rolagem da atividade pertence ao TE que a solicitar. O próprio TE define as consequências do teste.

As atividades listadas são respostas preparadas para a travessia. Os jogadores podem propor outra forma de lidar com o perigo. O mestre pode reconhecer que a proposta elimina a exposição ou definir uma atividade na hora.

## Atributos de um Travel Event

| Atributo | O que registrar |
| --- | --- |
| **Nome** | Um título curto para identificar o acontecimento. |
| **Descrição** | O que acabou de acontecer e quais sinais a expedição percebe. O evento costuma ser súbito e exigir reação imediata. Quando derivar de um perigo ambiental, descreva o que mudou durante a travessia. |
| **Teste de atividade sugerido** | Quais atividades precisam estar em execução antes do evento e quem pode rolar. Se houver várias, indique se qualquer uma habilita o teste ou se é preciso combiná-las. Se a exigência não estiver cumprida, vá direto para **Falha**. |
| **Sucesso** | O que acontece quando o teste inicial é bem-sucedido. |
| **Falha** | A consequência do teste malsucedido ou da falha automática. Este ramo pode incluir uma reação de última hora, com testes conforme a modalidade de viagem, ou um desafio de perícias (*Skill Challenge*) descrito aqui. |

Declarar a atividade evita o efeito habitual do EH. O teste do TE resolve a resposta a uma ocorrência específica. A falha automática pula o teste inicial e leva ao ramo de **Falha**, onde ainda podem existir reações. Um TE sem EH associado também pode usar uma atividade geral, como **Vigiar**. [Exemplo de mudança na trajetória de um meteoro](exemplos-de-viagem/chuva-de-meteoros.md#mudança-súbita-na-trajetória-de-um-meteoro)

## Atributos de uma Activity

| Atributo | O que registrar |
| --- | --- |
| **Nome** | Um verbo ou uma expressão que descreve o que o personagem faz. Exemplo: *Vigiar* ou *Observar Trajetórias dos Meteoros*. |
| **Descrição** | O que a pessoa faz e em que contexto. Quando a ação estiver ligada a um EH, cite o perigo pelo nome e descreva como a atividade ajuda a enfrentá-lo. |
| **Possible Event Checks** | Sugestões de perícias de D&D 5e que o mestre pode usar quando um TE pedir um teste dessa atividade. A escolha depende do evento e da abordagem do personagem. |
| **Performing** | O que a expedição obtém ao declarar a atividade. Quando ela satisfaz os requisitos de proteção do EH, o efeito negativo habitual é evitado automaticamente. |
| **Not Performing** | O que muda quando a atividade fica sem execução. Registre a proteção ou vantagem que deixa de estar disponível e qualquer consequência própria da omissão. Se isso deixar alguém exposto a um EH, remeta ao **Efeito negativo do perigo**. |

**Como os dois campos se complementam.** O **Efeito negativo do perigo** diz o que acontece com quem fica exposto. **Not Performing** diz o que muda ao deixar de executar uma atividade específica. Se um equipamento ou outra solução já satisfizer os requisitos do EH, a expedição continua protegida. Se um TE exigir a atividade para habilitar o teste inicial, o próprio evento define o ramo de **Falha**.

## Relações entre perigo, atividade e evento

- **Perigo → atividades (1 para 1 ou 1 para N).** Todo perigo ambiental tem pelo menos uma atividade associada. O material de Stormwreck prevê que um perigo possa exigir uma ou mais atividades conforme a travessia.
- **Atividade do perigo → eventos (1 para 1 ou 1 para N).** Na regra de design proposta para Avernus, cada atividade associada a um perigo tem pelo menos um evento de viagem que pode acioná-la ou colocá-la à prova. O grupo pode realizar a atividade durante a travessia mesmo numa vigília em que nenhum desses eventos aconteça.
- **Outros eventos de viagem.** Um evento também pode usar uma atividade geral de viagem. Na referência, a emboscada de um predador usa *Watch*. Assim, a regra acima vale para as atividades ligadas a perigos ambientais e permite registrar outros eventos de viagem por conta própria.

**Exemplo da referência.** O perigo **Gases vulcânicos** está ligado à atividade **Fumarole Navigation**, que orienta a passagem por áreas de gás. O evento **Nuvem densa de gás** coloca essa mesma atividade à prova quando a nuvem se aproxima.

As relações inversas ficam em aberto. Podemos decidir se uma atividade será reutilizada por vários perigos e se um mesmo evento oferecerá várias atividades como resposta à medida que surgirem exemplos.

## Perigos e eventos estáticos ou dinâmicos

**EH** e **TE** indicam o papel na viagem. **Estático** e **dinâmico** indicam como o perigo ou o evento ocupa o mapa.

| Tipo | Estático · posição fixa | Dinâmico · posição ou alcance variável |
| --- | --- | --- |
| **Environmental Hazard (EH)** | Um campo de poços de piche expõe a expedição a solo instável ao atravessar a região. | Um enxame errante ameaça a expedição na faixa que ocupa durante a vigília. |
| **Travel Event (TE)** | Uma passagem já desabada interrompe a rota em um hexágono específico. A expedição encontra o bloqueio ao chegar. | Uma frente de cascalho corta a rota onde a trajetória dela cruza a do grupo. |

**Estáticos** já estão presentes em um ponto ou área fixa do mapa e permanecem ali até que algo na narrativa os altere. A expedição encontra o perigo ou o evento quando entra na área. Por exemplo, **Gases Tóxicos Vulcânicos** podem ser um EH fixo numa zona vulcânica cerca de seis hexágonos ao sul do Forte Knucklebones.

**Dinâmicos** surgem quando uma condição é atendida. O fenômeno ocorre perto de onde a expedição está naquele momento, respeitando a área possível definida na ficha. Essa área pode ser uma região delimitada ou toda Avernus. A ficha indica também o que encerra o fenômeno. Por exemplo, uma rolagem de clima pode iniciar uma **Chuva de Meteoros** que afeta a região por onde a expedição viaja e cessa após oito horas, se essa for a duração estabelecida.

[Ideias de perigos ambientais para Avernus](perigos-ambientais.md)
