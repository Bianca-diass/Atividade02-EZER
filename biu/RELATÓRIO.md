1. As duas fases. Descreva cada uma em três linhas: o tema, o que o jogador faz nela, e uma
decisão de desenho que você tomou e o motivo.
- A primeira fase (game) é o cenário do Grassland, aquele campo aberto e ensolarado
que já vinha da atividade anterior — o jogador anda por ele até o fim, pulando
entre blocos e plataformas. A segunda fase (forest) é uma floresta de outono,
com paleta mais alaranjada e um clima mais fechado. Nela o jogador sobe por
plataformas até uma parte mais alta do cenário. A decisão de desenho principal
foi deixar a forest mais vertical que a game, justamente pra caber o requisito
da subida e pra não ficar "a mesma fase repintada"


2. O parallax. Quais valores de motion_scale você usou em cada camada, e como chegou neles. O
que mudou entre a primeira tentativa e a versão final?
Na fase game usei motion_scale (0,0), (0.1,0.1), (0.2,0.2), (0.3,0.3) e (0.8,0.8)
nas cinco camadas, do céu (parado) até a camada mais próxima (quase acompanhando
o jogador). Na forest usei (0.1,0), (0.2,0.3), (0.3,0.3), (0.4,0.4), (0.5,0) e
(0.8,0) — aqui dei escala vertical (o segundo valor) pras camadas do meio, porque
essa fase sobe e eu queria que o fundo respondesse também ao movimento vertical,
não só ao horizontal. No começo eu tinha colocado os mesmos valores em X e Y em
tudo, mas ficou rápido e estranho demais nas camadas de fundo, então fui baixando
até o efeito ficar mais sutil e crível.


3. A área secreta. Onde está a pista, onde está a entrada, e por que você as separou desse jeito.
Não coloquei uma pista visual separada da entrada — a camada "falso" usa os
mesmos tiles do terreno normal, então ela se camufla completamente com a
parede ao redor. A entrada em si fica escondida atrás dessa camada sem
colisão, na fase forest. Sei que isso deixa a área secreta mais difícil de
notar do que o ideal (o requisito pede uma pista que faça o jogador
desconfiar), mas prioritizei fazer o mecanismo funcionar (entrada escondida +
transição) antes de cuidar do acabamento visual da pista.


4. A câmera. Qual das duas formas você escolheu, e o que perderia com a outra.
Optei pela câmera como cena própria (entidades/camera.tscn), que acha o jogador
pelo grupo "player" em vez de ser filha direta do personagem. Escolhi assim porque
dá pra reaproveitar a mesma cena de câmera em várias fases sem duplicar nada — só
ajusto os limites (limit_left, limit_right, limit_bottom) em cada instância. Se
fosse filha do personagem, seria mais simples de montar, mas eu perderia essa
flexibilidade de trocar o alvo ou reusar a câmera separada da lógica do jogador.

5. A transição. Explique, para alguém que não assistiu à aula, por que a troca de fase não pode
ser chamada direto na detecção da colisão.
A troca de fase não pode ser chamada direto dentro do `_on_body_entered`, porque
nesse momento o motor de física ainda está no meio do processamento de colisões
daquele frame — trocar de cena ali no meio pode gerar erro ou comportamento
inconsistente, porque a área que disparou o evento deixa de existir enquanto ainda
está sendo processada. Por isso uso `call_deferred("load_next_scene")`: isso
adia a troca de cena pro momento seguro, depois que a física terminou de processar
o frame atual.


6. O que travou. Aponte um momento em que algo não funcionou, o que você achou que era a
causa, o que era de verdade, e como descobriu. Se as duas coincidirem, diga isso — mas descreva
o caminho.
O personagem não sumia atrás da parede falsa da área secreta — ele continuava
aparecendo na frente, mesmo com a camada "falso" ali. No começo achei que o
problema era a ordem dos nós na árvore de cena, então fiquei reorganizando os
nós sem efeito nenhum. Só depois percebi que o problema era o z_index: o
personagem tinha z_index = 1 e a camada "falso" não tinha z_index nenhum
(ficava em 0 por padrão) — como 1 é maior que 0, o personagem sempre desenhava
por cima. Resolvi dando um z_index maior que 1 pra camada "falso", pra ela
desenhar na frente do personagem quando ele entra atrás dela.
