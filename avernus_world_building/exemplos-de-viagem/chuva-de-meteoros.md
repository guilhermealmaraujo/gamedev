# Tempestade de Meteoros

Exemplo de travessia em elaboração. [Índice de exemplos](README.md)

## Environmental Hazard

- **Nome** — Tempestade de Meteoros.
- **Tipo** — Dinâmico. O EH começa quando a rolagem de clima seleciona **Chuva de Meteoros** e afeta toda Avernus, sem uma área delimitada no hexmap. Termina quando acaba a duração do resultado de clima.
- **Descrição** — O céu cor de ferrugem se rasga em riscos de fogo. No horizonte, um clarão branco recorta as serras por um instante. O estrondo chega depois, e outro rastro já desce na direção das planícies à frente.
- **Proteção** — Um membro da expedição declara **Observar Trajetórias dos Meteoros** e avisa o grupo para que possa desviar.
- **Efeito negativo do perigo** — Enquanto a expedição viaja sob a tempestade, o TE **Meteoro em Colisão** ocorre **a cada hora** se ninguém estiver executando **Observar Trajetórias dos Meteoros**. Com a atividade em execução, o TE ocorre **a cada duas horas**.

## Activity

- **Nome** — Observar Trajetórias dos Meteoros.
- **Descrição** — Acompanhar os rastros no céu e avisar a expedição sobre as trajetórias que cruzam o caminho.
- **Possible Event Checks** — Percepção ou Natureza são sugestões para o mestre, conforme a abordagem.
- **Performing** — A atividade reduz automaticamente a frequência do TE **Meteoro em Colisão** para uma vez a cada duas horas.
- **Not Performing** — O TE **Meteoro em Colisão** segue a frequência de uma vez por hora, conforme o **Efeito negativo do perigo**.

## Travel Event

### Meteoro em Colisão

- **Nome** — Meteoro em Colisão.
- **Descrição** — Um meteoro risca o céu, vindo de lado. Num instante, o rastro de fogo muda de rumo e aponta para o trecho que a expedição está prestes a cruzar.
- **Teste de atividade sugerido** — Quem já estava executando **Observar Trajetórias dos Meteoros** pode fazer um teste para avisar o grupo a tempo. Consulte a **tabela de velocidade e CD** (a definir) usando a velocidade da expedição quando o evento começou. Se ninguém estava executando a atividade, vá direto para **Falha**.
- **Sucesso** — O aviso chega a tempo e a expedição sai da trajetória do impacto.
- **Falha** — O meteoro cai na rota e resta uma reação de última hora. Para Destreza ou Pilotagem, consulte a mesma **tabela de velocidade e CD**.
  - **A pé** — Cada criatura exposta na trajetória faz uma salvaguarda de Destreza. Quem falhar sofre **2d6 de fogo + 2d6 de concussão**. Quem passar sofre metade do dano.
  - **Em veículo terrestre** — O piloto faz um teste de Pilotagem. Se falhar, o veículo sofre **2d6 de fogo + 2d6 de concussão**. Se passar, o veículo sofre metade do dano. Se receber **mais de 10 pontos de dano desse impacto**, aplique imediatamente **Flip**, resultado 20 da tabela **Mishaps** de *Descent into Avernus*, Apêndice B, p. 220.

**Referências para o primeiro teste em mesa.** O impacto combina fogo e concussão como [Meteor Swarm](https://www.dndbeyond.com/sources/dnd/basic-rules-2014/spells#MeteorSwarm), numa escala menor para um evento recorrente. Os 2d6 de fogo usam um meteoro de [Melf’s Minute Meteors](https://www.dndbeyond.com/spells/2393-melfs-minute-meteors) como referência. O gatilho de capotamento ao receber mais de 10 pontos de dano é específico deste evento. [Descent into Avernus](https://www.dndbeyond.com/sources/dnd/bgdia)
