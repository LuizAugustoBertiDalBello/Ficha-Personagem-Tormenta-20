# Ficha T20

Criador de fichas de **Tormenta20** gratuito e em português. Funciona direto no navegador, no computador ou no celular, e continua funcionando sem internet. Você escolhe raça, origem, classe e divindade, e a ficha calcula sozinha atributos, perícias, PV, PM, Defesa e ataques.

👉 **Abrir a ficha:** <https://luizaugustobertidalbello.github.io/Ficha-Personagem-Tormenta-20/>

> Ferramenta de fã, não oficial e sem vínculo com a Jambô Editora. Veja [Créditos](#créditos-e-aviso).

---

## Sumário

- [O que a ficha faz](#o-que-a-ficha-faz)
- [Primeiros passos](#primeiros-passos)
- [Criando o personagem](#criando-o-personagem)
- [Subindo de nível](#subindo-de-nível)
- [Distinções](#distinções)
- [Na mesa de jogo](#na-mesa-de-jogo)
- [Onde ficam as fichas (importante!)](#onde-ficam-as-fichas-importante)
- [Imprimir ou gerar PDF](#imprimir-ou-gerar-pdf)
- [Preferências e ajustes](#preferências-e-ajustes)
- [O que a ficha não calcula sozinha](#o-que-a-ficha-não-calcula-sozinha)
- [Conteúdo incluído](#conteúdo-incluído)
- [Perguntas frequentes](#perguntas-frequentes)
- [Para quem mantém este repositório](#para-quem-mantém-este-repositório)
- [Créditos e aviso](#créditos-e-aviso)

---

## O que a ficha faz

- Guia a criação passo a passo e avisa o que ainda falta escolher.
- Calcula atributos, perícias, PV, PM, Defesa, deslocamento, carga, CD de magias e ataques.
- Inclui 18 classes, 19 classes variantes, 79 raças, 142 origens, 12 distinções, 92 deuses (72 deles menores), poderes, magias e equipamentos (detalhes em [Conteúdo incluído](#conteúdo-incluído)).
- Tem multiclasse, retrato do personagem, rolagem de dados com um clique, controle de PV e PM, condições e inventário.
- Guarda vários personagens, salva sozinha e exporta e importa fichas em arquivo.
- Tem tema claro e escuro e versão para imprimir ou salvar em PDF.

## Primeiros passos

1. **Abra o link da ficha** no navegador (Chrome, Edge, Firefox, Safari...). No celular também funciona.
2. **Dê um nome ao personagem** no campo grande do topo da ficha.
3. **Siga as quatro caixas do topo:** Raça → Origem → Classe → Divindade.
4. O quadro **"Faltam N escolhas"** lista tudo o que ainda está pendente. Clique num item para ir direto até ele.

> 💡 Para usar **sem internet**, baixe o [`index.html`](https://github.com/LuizAugustoBertiDalBello/Ficha-Personagem-Tormenta-20/blob/main/index.html) deste repositório (no arquivo, clique em **Download raw file**) e abra no navegador com dois cliques. Tudo vem dentro dele.

## Criando o personagem

### Raça

Clique na caixa **Raça**, toque numa raça para ver os detalhes e clique em **Escolher**. Se a raça dá bônus livres de atributo ou tem opções (heranças, por exemplo), escolha-os no painel que aparece logo abaixo das caixas.

### Origem

Na caixa **Origem**, escolha a sua. As origens do livro básico pedem **2 benefícios** (perícias ou poderes da lista). As **regionais** já trazem um benefício fixo. Os itens da origem aparecem no painel; adicione-os pelo inventário.

### Classe

Na caixa **Classe**, escolha a classe e depois marque no painel:

- as **perícias da classe** (as fixas já vêm marcadas);
- as **escolhas** que a classe pede (caminho do arcanista, devoção etc.);
- as **escolas de magia**, para bardos e druidas.

As **classes variantes** (Necromante, Duelista, Usurpador, Atleta, Burguês e as outras) aparecem logo abaixo da classe básica, marcadas como "Variante de...". Uma variante troca as habilidades da classe básica, mas usa a mesma lista de poderes. Não dá para fazer multiclasse entre uma classe e a variante dela.

### Divindade

Ser devoto é opcional para a maioria das classes e dá **1 poder concedido**. Clérigos, druidas, paladinos e frades ganham 2 (e algumas variantes também). A ficha avisa quando a classe exige ou proíbe certos deuses.

Com o livro **Dragão Brasil** ligado, a lista traz também 10 **deuses menores** da revista: as deusas de *Legend of Zelda* (Din, Farore, Nayru e Hylia), os Perpétuos de *Sandman* (Desejo, Desespero, Morte e Sonho), Eucharion e a Santa Bola de Fogo.

#### Deuses menores do Guia

Com o **Guia de Deuses Menores** ligado, a lista ganha 59 deuses menores (de A Espada-Deus a Zakharov, passando por Akok, Hippion, Sckhar e o Deus das Cidades). Com **Deuses & Heróis** ligado, entram também Gwendolynn, Mauziell e Tibar. Cada um mostra o **status divino** (de 1 a 5), a natureza, os devotos e o poder concedido. A ficha aplica sozinha as regras do guia:

- cada deus menor concede **um único poder**;
- quem ganharia dois poderes (clérigos, druidas, frades e paladinos) recebe, no lugar do segundo, **PM extras iguais a 1 + o status do deus**, limitados pelo nível do personagem;
- devotos conjuradores divinos só lançam magias **até o círculo igual ao status** do deus. A seção de magias mostra o limite, e a ficha avisa se houver magia acima dele;
- todo deus menor aceita clérigos e frades. Druidas e paladinos só podem ser devotos se aparecerem na lista de devotos do deus (cada deus tem um único paladino por vez). A ficha avisa quando a classe não é aceita.

Alguns deuses do guia estão **mortos** na época atual de Arton, como Altair, Betsumial, Cette, Goharom, Granto e Lupan. A lista os marca como "morto", e o painel lembra de combinar com o mestre. Sartan, o Deus da Desolação, não é permitido para jogadores e ficou de fora.

### Atributos

Escolha o método no quadro **Atributos**:

- **Pontos:** você tem 10 pontos para distribuir com os botões − e +.
- **Rolagem:** clique em **Rolar 4d6 seis vezes** e escolha qual resultado vai em cada atributo.
- **Livre:** digite o valor de cada atributo.

Os bônus de raça, origem e poderes entram sozinhos. Embaixo de cada atributo aparece de onde vem cada parte do valor.

### Perícias

Na lista de perícias, a **bolinha** mostra se ela é treinada. Os treinos vêm da classe, da origem, da Inteligência e de poderes. Você também pode marcar uma perícia à mão clicando na bolinha. A Inteligência dá perícias extras, escolhidas no painel da classe.

### Poderes

No painel da classe, clique em **Escolher poder** nos níveis que dão poder. Você pode pegar um poder da classe ou um poder geral (Combate, Destino, Magia, Tormenta...). A ficha mostra os pré-requisitos, marcando o que você já cumpre e o que falta.

### Magias

Conjuradores têm a seção **Magias**. Clique em **Adicionar magia** para escolher da lista permitida para a sua classe, com filtros por círculo e escola. A ficha mostra quantas magias você pode conhecer e a CD.

### Equipamento e dinheiro

Na seção de inventário:

- **Montar equipamento inicial:** monta o kit do 1º nível (arma, armadura, mochila e dinheiro).
- **Adicionar item:** abre o catálogo de armas, armaduras, escudos e itens. **Comprar** já desconta o preço do seu dinheiro. Também dá para criar itens próprios da mesa.
- Marque armas, armaduras e escudos como **em uso** para que entrem nos ataques e na Defesa.
- No máximo 4 itens vestidos dão benefício. A ficha avisa quando você passa disso.

### Retrato

Clique no quadro **Retrato**, ao lado do nome, ou arraste uma imagem até ele. Depois, arraste a foto dentro do quadro (ou use as setas do teclado) para enquadrar o rosto.

## Subindo de nível

1. No painel da classe, clique no botão **+** ao lado do número de níveis.
2. A ficha recalcula PV, PM, perícias e Defesa e mostra o que o novo nível pede: um poder novo, magias, escolhas da classe.
3. Para **multiclasse**, clique em **Adicionar outra classe**, no fim do painel da classe. O nível total não passa de 20.
4. Criando um personagem acima do 1º nível? O botão **Dinheiro do Nº nível** coloca o dinheiro inicial certo para o nível.

## Distinções

Distinções são caminhos especiais publicados na revista *Dragão Brasil*: ordens, tradições e pactos que o personagem conquista **dentro da história**, combinando com o mestre. Cada uma tem uma admissão, uma marca (habilidade que vem na hora) e poderes exclusivos.

1. Em **Habilidades e poderes**, clique em **Distinções** (o botão aparece com o livro Dragão Brasil ligado).
2. Toque numa distinção para ler a admissão, a marca e os poderes. Quando o personagem a conquistar na mesa, clique em **Conquistar**.
3. A marca entra na ficha. Quando o efeito dela é um número (como o bônus em Sobrevivência do Explorador Destemido), a ficha soma sozinha.
4. A partir do **5º nível**, os poderes da distinção aparecem na aba **Distinções** ao escolher um poder, no lugar de um poder de classe ou em **Adicionar poder**. A ficha confere os pré-requisitos, inclusive os que pedem outros poderes da mesma distinção.

As 12 distinções incluídas: Andarilho do Ocaso, Campeão das Guildas, Cavaleiro Silvestre, Centurião, Explorador Destemido, Furioso Cinzento, Irmão Inseparável, Lobo Lunar, Menestrel Maldito, Mestre da Fúria Fria, Presa de Coral e Xerife de Azgher.

## Na mesa de jogo

- **Rolar dados:** clique no nome de uma perícia ou resistência. Nos ataques, clique na linha para rolar o ataque e o dano juntos. O resultado aparece no canto da tela.
- **PV e PM:** digite a quantidade no campo do meio e use **−** (dano, gasto) ou **+** (cura, recuperação). Há também campos para pontos temporários. **Recuperar tudo** devolve PV e PM ao máximo.
- **Condições:** abra **Condições** e marque as que estão valendo (abalado, caído etc.). Com o livro Dragão Brasil ligado, aparecem também as condições novas da revista (molhado, arrefecido, eletrificado, abençoado...), e a ficha mostra a regra de cada uma que estiver marcada.
- **Anotações:** a seção do fim da ficha guarda aparência, personalidade, história e anotações livres.

## Onde ficam as fichas (importante!)

As fichas são **salvas automaticamente no navegador** em que você as criou. Não precisa de conta nem de cadastro, mas isso tem consequências:

- **Em outro computador ou no celular, elas não aparecem sozinhas.** Para levar uma ficha, use **Exportar**. Ele baixa um arquivo `.t20.json`; abra a ficha no outro aparelho e use **Importar**.
- **Limpar os dados do navegador apaga as fichas.** A janela anônima também não guarda nada.
- 💾 Exporte uma cópia de vez em quando, como backup.

No topo da ficha você também:

- troca de personagem no menu com os nomes;
- cria outro com **Novo personagem**;
- faz uma cópia com **Duplicar**;
- apaga com **Excluir** (clique duas vezes para confirmar).

## Imprimir ou gerar PDF

Clique em **Imprimir**. A ficha gera uma versão limpa, sem botões, em páginas A4. Para ter um PDF, escolha **Salvar como PDF** no lugar da impressora.

## Preferências e ajustes

- **Tema:** alterna entre automático, claro e escuro.
- **Livros:** nas listas de escolha, os botões **Tormenta20**, **Ameaças / Atlas de Arton**, **Deuses & Heróis**, **Dragão Brasil**, **Guia de Deuses Menores**, **Guia de NPCs** e **Uma Visita a Vectora** mostram ou escondem o conteúdo de cada livro. Livros novos já chegam ligados.
- **Ajustes manuais** (seção Anotações): soma bônus que a ficha não calcula sozinha, como itens mágicos, bênçãos e regras da mesa, em PV, PM, Defesa, deslocamento, carga, RD, atributos e perícias.
- **Ajuda:** o botão Ajuda resume tudo isto dentro da própria ficha.

## O que a ficha não calcula sozinha

- **Bônus condicionais** (contra certo inimigo, em certo terreno, enquanto uma habilidade está ativa) aparecem só no texto. Use os **Ajustes manuais** se quiser somá-los.
- Alguns **pré-requisitos** aparecem como "confira". Nesses casos, quem decide é você e o mestre.
- A **admissão** numa distinção acontece na história: a ficha só registra a distinção que você marcar.
- Algumas escolhas livres, como os pontos de atributo do Vassalo nos níveis altos, entram pelos **Ajustes manuais**.
- Itens que valem fora do inventário, como as esculturas de Vectora (+2 ou +5 PM guardadas no lar), também entram pelos **Ajustes manuais**.
- Os textos são **resumos** das regras. Para o texto completo, consulte os livros oficiais.

## Conteúdo incluído

| Tipo | O que vem na ficha |
| --- | --- |
| **Classes** | 18: Arcanista, Bárbaro, Bardo, Bucaneiro, Caçador, Cavaleiro, Clérigo, Druida, Guerreiro, Inventor, Ladino, Lutador, Nobre, Paladino, Frade, Treinador, Místico e Samurai |
| **Classes variantes** | 19: Necromante, Sentinela, Machado de Pedra, Magimarcialista, Duelista, Miragem, Seteiro, Vassalo, Usurpador, Cruzado, Ermitão, Inovador, Alquimista, Ventanista, Capanga, Atleta, Burguês, Comandante e Santo |
| **Raças** | 79 |
| **Origens** | 142 (101 regionais) |
| **Distinções** | 12, com 69 poderes |
| **Poderes** | 231 gerais, 750 de classe, 223 concedidos e 96 de raça |
| **Deuses** | 92: 20 maiores e 72 menores (59 do Guia de Deuses Menores, 10 da Dragão Brasil e 3 de Deuses & Heróis) |
| **Magias** | 275, do 1º ao 5º círculo |
| **Equipamento** | 111 armas, 23 armaduras, 7 escudos e 318 itens |
| **Condições** | 34, mais 28 da Dragão Brasil |

Livros e fontes: *Tormenta20 (Edição Jogo do Ano)*, *Ameaças de Arton*, *Atlas de Arton*, *Deuses & Heróis de Arton*, *Guia de Deuses Menores*, *Guia de NPCs*, *Uma Visita a Vectora* e a revista *Dragão Brasil*.

Do **Guia de NPCs** entraram o que serve para personagens jogadores: 5 armas (cajado de batalha, kum'shrak, maça de guerra, machado de lenha e pistola-tambor), a magia Preparação de Batalha, os poderes Caminho da Mão Vazia e Serpentes Dracônicas (de arcanista) e os poderes concedidos que o guia repete. De **Uma Visita a Vectora** entraram 25 itens das lojas da cidade (instante engarrafado, chave dimensional, pó de estrela cadente, figurino teatral e outros). As fichas dos NPCs, os serviços, as melhorias de itens e as criaturas à venda ficaram de fora.

## Perguntas frequentes

### Minhas fichas sumiram, o que houve?

Provavelmente você abriu em outro navegador ou aparelho, numa janela anônima, ou os dados do navegador foram limpos. Se tiver um arquivo exportado, use **Importar**.

### Funciona no celular?

Sim. No celular, os botões do topo ficam no **Menu**.

### Posso usar com meus amigos?

Pode. Cada um abre o link no próprio aparelho, e as fichas de cada pessoa ficam no navegador dela. Para mostrar uma ficha ao mestre, exporte e mande o arquivo.

### Preciso de internet?

Só para abrir o link. Depois de carregada, a ficha funciona offline. Se preferir, baixe o `index.html` e use direto do computador.

### Encontrei um erro numa regra, e agora?

Abra uma [*issue*](https://github.com/LuizAugustoBertiDalBello/Ficha-Personagem-Tormenta-20/issues) aqui no GitHub contando qual é a regra e onde ela aparece.

## Para quem mantém este repositório

### Publicar no GitHub Pages

1. Coloque o `index.html` (e este `README.md`) na raiz do repositório, pelo botão **Add file → Upload files**.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, depois a branch **main** e a pasta **/ (root)**, e clique em **Save**.
4. Em cerca de um minuto, o site fica em <https://luizaugustobertidalbello.github.io/Ficha-Personagem-Tormenta-20/>.
5. Para o link aparecer na página do repositório, clique na engrenagem de **About** e marque **Use your GitHub Pages website**.

### Atualizar a ficha

Envie o `index.html` novo pelo mesmo **Upload files**, substituindo o antigo. As fichas de quem já usa não se perdem, porque ficam no navegador de cada pessoa, não no arquivo.

## Créditos e aviso

- Ferramenta de fã, gratuita e **não oficial**, sem vínculo com a Jambô Editora. *Tormenta* e *Tormenta20* pertencem à Jambô Editora e aos seus autores.
- As regras foram resumidas com palavras próprias a partir da [Tormenta Collab Wiki](https://tormenta-collab.fandom.com/pt-br/wiki/Tormenta_Collab_Wiki). Para o texto completo, use os livros oficiais. Apoie quem faz o jogo!
- Tipografia: Alegreya e Alegreya Sans, de Juan Pablo del Peral (Huerta Tipográfica), sob a licença SIL Open Font License.
